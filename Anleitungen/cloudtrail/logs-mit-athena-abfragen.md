[Startseite](../../README.md) · [CloudTrail](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# CloudTrail-Logs mit Athena abfragen (SQL)

**Dienst:** Athena, CloudTrail, S3 · **Stichwörter:** athena, sql, create external table, partition projection, cloudtrail logs, useridentity, start-query-execution, abfrage, query result location, cloudtrail lake

## Ziel
Athena durchsucht Dateien in S3 mit SQL. So findest du auch Aktionen, die älter als 90 Tage sind.

**CloudTrail Lake ist seit dem 31. Mai 2026 für neue Kunden geschlossen.** Nimm Athena.

## Voraussetzungen
- [Trail](trail-fuer-alle-regionen.md) (dauerhafte Aufzeichnung) hat schon Dateien geliefert.
- Athena kostet pro durchsuchter Menge. Darum immer einen Tag angeben.

## Schritte in der Konsole
1. S3 → **Create bucket** → Name `firma-athena-111122223333` → **Create bucket**.
2. Athena → **Query editor**.
3. **Settings** → **Manage** → **Location of query result** `s3://firma-athena-111122223333/` → **Save**.
4. `CREATE DATABASE IF NOT EXISTS audit` eingeben → **Run**.
5. Dieses SQL einfügen. `BUCKET`, `KONTO`, `REGION` überall und `STARTTAG` (z. B. `2026/12/01`) ersetzen → **Run**:
   ```sql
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
   ```
6. Suchen, Tag anpassen → **Run**:
   ```sql
   SELECT eventtime, useridentity.arn, eventname, sourceipaddress
   FROM audit.cloudtrail_logs
   WHERE timestamp = '2026/12/29' AND readonly = 'false'
   ORDER BY eventtime DESC LIMIT 20
   ```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Bedingung nach `WHERE` |
|---|---|
| Eine bestimmte Aktion | `eventname = 'DeleteBucket'` |
| Abgelehnte Zugriffe | `errorcode IS NOT NULL` |
| Eine IP | `sourceipaddress = '203.0.113.10'` |
| Mehrere Tage | `timestamp BETWEEN '2026/12/01' AND '2026/12/29'` |

## Prüfen
Unten stehen Zeilen mit Zeit, Benutzer und Aktion.

## Typische Fehler
- 0 Zeilen → Pfad bei `LOCATION` und ganz unten mit dem Bucket vergleichen.
- IAM fehlt → zweite Tabelle für `us-east-1` anlegen.
- `No output location provided` → Schritt 3 fehlt.
- Tabelle gibt es schon → `DROP TABLE audit.cloudtrail_logs`.

## Aufräumen
`DROP TABLE audit.cloudtrail_logs`, `DROP DATABASE audit`, dann den Bucket `firma-athena-…` leeren und löschen.

## Mehr dazu
[CloudTrail einfach erklärt](einfach-erklaert.md) · AWS: [Tabelle](https://docs.aws.amazon.com/athena/latest/ug/create-cloudtrail-table-partition-projection.html), [Beispiele](https://docs.aws.amazon.com/athena/latest/ug/query-examples-cloudtrail-logs.html), [Lake geschlossen](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake-service-availability-change.html)
