[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Replikation in einen zweiten Bucket einrichten

**Dienst:** S3 · **Stichwörter:** s3, replikation, replication, crr, srr, cross-region, zweiter bucket, kopie, replication rule, iam rolle, versioning, replicationstatus, delete marker

## Ziel
Neue Objekte aus `firma-reports` werden automatisch in `firma-reports-kopie` kopiert, in derselben oder einer anderen Region.

## Voraussetzungen
- Quell-Bucket `firma-reports` mit Versioning, siehe [bucket-privat-versioning-verschluesselung.md](bucket-privat-versioning-verschluesselung.md).
- Ziel-Bucket `firma-reports-kopie`, ebenfalls mit Versioning. Beide Buckets brauchen Versioning.
- Eine IAM-Rolle, die S3 übernehmen darf. Die Konsole kann sie beim Anlegen der Regel selbst erstellen. Wer die Regel anlegt, braucht `iam:PassRole` für diese Rolle.

## Schritte in der Konsole
1. Ziel-Bucket `firma-reports-kopie` anlegen (Region nach Aufgabe), Versioning einschalten.
2. Quell-Bucket → Management → Replication rules → Create replication rule.
3. Replication rule name `nach-kopie`. Status bleibt Enabled.
4. Source bucket: «Apply to all objects in the bucket» oder «Limit the scope of this rule using one or more filters» mit Include prefix (Ordner mit `/` am Ende, z. B. `reports/`).
5. Destination: «Choose a bucket in this account» → `firma-reports-kopie`. Fehlt dort Versioning, zeigt die Konsole eine Warnung mit «Enable versioning».
6. IAM role: «Create new role» (empfohlen) oder die vorbereitete Rolle wählen.
7. Ist der Quell-Bucket mit SSE-KMS verschlüsselt: unter Encryption «Replicate» wählen, dann «Specify destination key» und den Key im Ziel angeben.
8. Delete marker replication nur anhaken, wenn verlangt. Save.

## Schritte mit der CLI
```bash
QUELLE=firma-reports
ZIEL=firma-reports-kopie
ZIEL_REGION=eu-west-1   # bei Same-Region-Replikation: eu-central-1

# 1. Ziel-Bucket mit Versioning
aws s3api create-bucket --bucket $ZIEL --region $ZIEL_REGION \
  --create-bucket-configuration LocationConstraint=$ZIEL_REGION
aws s3api put-bucket-versioning --bucket $ZIEL --versioning-configuration Status=Enabled
aws s3api put-public-access-block --bucket $ZIEL \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true

# 2. Rolle: Vertrauen fuer S3
cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "s3.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
EOF
python3 -m json.tool trust.json > /dev/null && echo "JSON ok"
ROLE_ARN=$(aws iam create-role --role-name s3-replikation-firma-reports \
  --assume-role-policy-document file://trust.json --query Role.Arn --output text)

# 3. Rechte der Rolle (gleich wie Policy/s3/s3-replikation-rolle.md)
cat > repl-rechte.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow",
      "Action": ["s3:GetReplicationConfiguration", "s3:ListBucket"],
      "Resource": "arn:aws:s3:::$QUELLE" },
    { "Effect": "Allow",
      "Action": ["s3:GetObjectVersionForReplication", "s3:GetObjectVersionAcl", "s3:GetObjectVersionTagging"],
      "Resource": "arn:aws:s3:::$QUELLE/*" },
    { "Effect": "Allow",
      "Action": ["s3:ReplicateObject", "s3:ReplicateDelete", "s3:ReplicateTags"],
      "Resource": "arn:aws:s3:::$ZIEL/*" }
  ]
}
EOF
python3 -m json.tool repl-rechte.json > /dev/null && echo "JSON ok"
aws iam put-role-policy --role-name s3-replikation-firma-reports \
  --policy-name replikation --policy-document file://repl-rechte.json

# 4. Replikationsregel am Quell-Bucket
cat > replication.json <<EOF
{
  "Role": "$ROLE_ARN",
  "Rules": [{
    "ID": "nach-kopie",
    "Status": "Enabled",
    "Priority": 1,
    "Filter": { "Prefix": "" },
    "DeleteMarkerReplication": { "Status": "Disabled" },
    "Destination": { "Bucket": "arn:aws:s3:::$ZIEL" }
  }]
}
EOF
python3 -m json.tool replication.json > /dev/null && echo "JSON ok"
aws s3api put-bucket-replication --bucket $QUELLE --replication-configuration file://replication.json
```
Mit `Filter` verlangt S3 zusätzlich `Priority` und `DeleteMarkerReplication`. Bei einem Tag-Filter muss `DeleteMarkerReplication` auf `Disabled` stehen.

Quelle mit SSE-KMS: In die Regel kommen zusätzlich `"SourceSelectionCriteria": {"SseKmsEncryptedObjects": {"Status": "Enabled"}}` und unter `Destination` `"EncryptionConfiguration": {"ReplicaKmsKeyID": "<Key-ARN im Ziel>"}`. Ohne diese Angaben repliziert S3 KMS-verschlüsselte Objekte nicht. Die Rolle braucht dann zusätzlich KMS-Rechte. Welche genau, steht in der S3-Doku unter «Replicating encrypted objects», das habe ich nicht nachgelesen.

## Prüfen, ob es geht
```bash
aws s3api get-bucket-replication --bucket firma-reports
# erwartet: Regel "nach-kopie", "Status": "Enabled", deine Rollen-ARN

echo "test" > repl.txt
aws s3 cp repl.txt s3://firma-reports/repl.txt
aws s3api head-object --bucket firma-reports --key repl.txt --query ReplicationStatus
# erwartet: zuerst "PENDING", nach kurzer Zeit "COMPLETED"

aws s3api head-object --bucket firma-reports-kopie --key repl.txt --region eu-west-1 \
  --query ReplicationStatus
# erwartet: "REPLICA"
# Moegliche Werte an der Quelle laut CLI-Hilfe: PENDING, COMPLETED, FAILED
```

## Typische Fehler
- Regel lässt sich nicht speichern → Versioning fehlt an Quelle oder Ziel → bei beiden einschalten.
- Alte Objekte fehlen im Ziel → die Regel kopiert nur neue Uploads → bestehende Objekte nur über die einmalige Batch-Replikation, sonst neu hochladen.
- Regel lässt sich nicht speichern, Berechtigungsfehler, obwohl S3-Rechte da sind → dir fehlt `iam:PassRole` auf die Rolle → Recht ergänzen.
- Status bleibt `FAILED` → Rolle darf nicht lesen oder schreiben (oder KMS fehlt) → Rechte der Rolle mit der Policy-Vorlage vergleichen.
- KMS-verschlüsselte Objekte kommen nicht an → `SourceSelectionCriteria` und `ReplicaKmsKeyID` fehlen → in die Regel eintragen.
- Fehler beim Speichern mit `Filter` → `Priority` oder `DeleteMarkerReplication` fehlt → beide ergänzen.
- Gelöschte Objekte bleiben im Ziel → so gewollt, Delete Markers werden nur mit `DeleteMarkerReplication` `Enabled` übertragen.

## Aufräumen
1. Regel löschen: `aws s3api delete-bucket-replication --bucket firma-reports`.
2. Beide Buckets leeren (alle Versionen) und löschen.
3. Rolle: `aws iam delete-role-policy --role-name s3-replikation-firma-reports --policy-name replikation`, dann `aws iam delete-role --role-name s3-replikation-firma-reports`.

## Passende Policys
- [../../Policy/s3/s3-replikation-rolle.md](../../Policy/s3/s3-replikation-rolle.md)
- [../../Policy/vertrauen/trust-s3-replikation.md](../../Policy/vertrauen/trust-s3-replikation.md)
- [../../Policy/secrets-ssm-kms/kms-key-nutzen.md](../../Policy/secrets-ssm-kms/kms-key-nutzen.md)
- [../../Policy/iam/iam-passrole.md](../../Policy/iam/iam-passrole.md)
