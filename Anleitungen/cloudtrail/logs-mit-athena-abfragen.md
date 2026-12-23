[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# CloudTrail-Logs mit Athena abfragen (SQL)

**Dienst:** Athena, CloudTrail, S3 · **Stichwörter:** athena, sql, create external table, partition projection, cloudtrail logs, useridentity, start-query-execution, abfrage, query result location, cloudtrail lake

## Ziel
Alle Logs eines Trails mit SQL durchsuchen, auch älter als 90 Tage.

**CloudTrail Lake ist seit dem 31. Mai 2026 für neue Kunden geschlossen.** Nimm Athena.

## Voraussetzungen
- Trail läuft und hat schon Dateien geliefert: [Trail für alle Regionen](trail-fuer-alle-regionen.md).
- Athena kostet pro durchsuchter Datenmenge. Darum immer nach `timestamp` (Tag) einschränken.

## Schritte in der Konsole
1. S3 → **Create bucket** → Name `firma-athena-111122223333` → **Create bucket**. Hier landen die Ergebnisse.
2. Athena → **Query editor**. Region wie der Log-Bucket.
3. **Settings** → **Manage** → **Location of query result** `s3://firma-athena-111122223333/` → **Save**.
4. `CREATE DATABASE IF NOT EXISTS audit` einfügen → **Run**.
5. SQL aus `tabelle.sql` (unten) einfügen. `BUCKET`, `KONTO`, `REGION` und `STARTTAG` (z. B. `2026/12/01`) ersetzen → **Run**.
6. Eine Abfrage aus «Prüfen» einfügen, `$HEUTE` durch den Tag ersetzen (z. B. `2026/12/23`) → **Run**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
LOG_BUCKET=firma-audit-$KONTO
ERGEBNIS=firma-athena-$KONTO

# 1. Bucket für die Ergebnisse
aws s3api create-bucket --bucket $ERGEBNIS \
  --create-bucket-configuration LocationConstraint=$AWS_REGION

# 2. Tabelle beschreiben
cat > tabelle.sql <<'EOF'
CREATE EXTERNAL TABLE audit.cloudtrail_logs(
    eventversion STRING,
    useridentity STRUCT<
        type: STRING,
        principalid: STRING,
        arn: STRING,
        accountid: STRING,
        invokedby: STRING,
        accesskeyid: STRING,
        username: STRING,
        onbehalfof: STRUCT<
             userid: STRING,
             identitystorearn: STRING>,
        sessioncontext: STRUCT<
            attributes: STRUCT<
                mfaauthenticated: STRING,
                creationdate: STRING>,
            sessionissuer: STRUCT<
                type: STRING,
                principalid: STRING,
                arn: STRING,
                accountid: STRING,
                username: STRING>,
            ec2roledelivery:string,
            webidfederationdata: STRUCT<
                federatedprovider: STRING,
                attributes: map<string,string>>
        >
    >,
    eventtime STRING,
    eventsource STRING,
    eventname STRING,
    awsregion STRING,
    sourceipaddress STRING,
    useragent STRING,
    errorcode STRING,
    errormessage STRING,
    requestparameters STRING,
    responseelements STRING,
    additionaleventdata STRING,
    requestid STRING,
    eventid STRING,
    readonly STRING,
    resources ARRAY<STRUCT<
        arn: STRING,
        accountid: STRING,
        type: STRING>>,
    eventtype STRING,
    apiversion STRING,
    recipientaccountid STRING,
    serviceeventdetails STRING,
    sharedeventid STRING,
    vpcendpointid STRING,
    vpcendpointaccountid STRING,
    eventcategory STRING,
    addendum STRUCT<
      reason:STRING,
      updatedfields:STRING,
      originalrequestid:STRING,
      originaleventid:STRING>,
    sessioncredentialfromconsole STRING,
    edgedevicedetails STRING,
    tlsdetails STRUCT<
      tlsversion:STRING,
      ciphersuite:STRING,
      clientprovidedhostheader:STRING>
  )
PARTITIONED BY (
   `timestamp` string)
ROW FORMAT SERDE 'org.apache.hive.hcatalog.data.JsonSerDe'
STORED AS INPUTFORMAT 'com.amazon.emr.cloudtrail.CloudTrailInputFormat'
OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
  's3://BUCKET/AWSLogs/KONTO/CloudTrail/REGION'
TBLPROPERTIES (
  'projection.enabled'='true',
  'projection.timestamp.format'='yyyy/MM/dd',
  'projection.timestamp.interval'='1',
  'projection.timestamp.interval.unit'='DAYS',
  'projection.timestamp.range'='STARTTAG,NOW',
  'projection.timestamp.type'='date',
  'storage.location.template'='s3://BUCKET/AWSLogs/KONTO/CloudTrail/REGION/${timestamp}')
EOF
sed -i "s|BUCKET|$LOG_BUCKET|g; s|KONTO|$KONTO|g; s|REGION|$AWS_REGION|g; s|STARTTAG|$(date -u -d '-30 days' +%Y/%m/%d)|" tabelle.sql

# 3. Funktion: SQL starten, warten, Ergebnis zeigen
frage() {
  ID=$(aws athena start-query-execution --query-string "$1" \
    --result-configuration OutputLocation=s3://$ERGEBNIS/ \
    --query QueryExecutionId --output text)
  while S=$(aws athena get-query-execution --query-execution-id $ID \
      --query QueryExecution.Status.State --output text); \
    [ "$S" = QUEUED ] || [ "$S" = RUNNING ]; do sleep 2; done
  echo "Status: $S"
  aws athena get-query-execution --query-execution-id $ID \
    --query QueryExecution.Status.StateChangeReason --output text
  aws athena get-query-results --query-execution-id $ID \
    --query 'ResultSet.Rows[*].Data[*].VarCharValue' --output text
}

# 4. Datenbank und Tabelle anlegen
frage "CREATE DATABASE IF NOT EXISTS audit"
frage "$(cat tabelle.sql)"
```

## Prüfen, ob es geht
```bash
HEUTE=$(date -u +%Y/%m/%d)

# Wer hat heute etwas geändert?
frage "SELECT eventtime, useridentity.arn, eventname, sourceipaddress
FROM audit.cloudtrail_logs
WHERE timestamp = '$HEUTE' AND readonly = 'false'
ORDER BY eventtime DESC LIMIT 20"

# Welche Zugriffe wurden abgelehnt?
frage "SELECT useridentity.arn, eventname, errorcode, count(*) AS anzahl
FROM audit.cloudtrail_logs
WHERE timestamp = '$HEUTE' AND errorcode IS NOT NULL
GROUP BY 1, 2, 3 ORDER BY anzahl DESC LIMIT 20"
```
Erwartet: `Status: SUCCEEDED` und Zeilen mit Benutzer und Aktion.

## Typische Fehler
- 0 Zeilen → Pfad in `LOCATION` und `storage.location.template` mit `aws s3 ls` vergleichen.
- 0 Zeilen für IAM → die Tabelle gilt für eine Region. Für IAM eine zweite Tabelle mit `us-east-1` anlegen.
- `No output location provided` → Ergebnis-Bucket fehlt.
- `Access Denied` → Leserecht auf den Log-Bucket fehlt, bei KMS auch `kms:Decrypt`.
- Tabelle gibt es schon → zuerst `DROP TABLE audit.cloudtrail_logs`.

## Aufräumen
```bash
frage "DROP TABLE audit.cloudtrail_logs"
frage "DROP DATABASE audit"
aws s3 rm s3://$ERGEBNIS --recursive
aws s3api delete-bucket --bucket $ERGEBNIS
rm tabelle.sql
```
Die Logs selbst bleiben erhalten.

## Mehr dazu
- AWS: [Tabelle mit Partition Projection](https://docs.aws.amazon.com/athena/latest/ug/create-cloudtrail-table-partition-projection.html), [Beispiel-Abfragen](https://docs.aws.amazon.com/athena/latest/ug/query-examples-cloudtrail-logs.html), [CloudTrail Lake geschlossen](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake-service-availability-change.html)
- [Logs mit jq lesen](log-datei-aus-s3-lesen-mit-jq.md) (schneller für einen einzelnen Tag)
