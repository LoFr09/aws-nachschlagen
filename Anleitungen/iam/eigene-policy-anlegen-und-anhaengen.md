[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Eigene IAM-Policy anlegen, anhängen und ändern

**Dienst:** IAM · **Stichwörter:** customer managed policy, eigene policy, create-policy, attach-role-policy, attach-group-policy, policy version, json editor, least privilege, resource arn, inline policy, put-role-policy

## Ziel

Eine eigene (customer managed) Policy mit genau den nötigen Rechten auf genau die nötige Ressource anlegen und an Rolle, Gruppe oder Benutzer hängen. Später eine neue Version davon einspielen.

## Voraussetzungen

Die Ressource, auf die die Policy zeigt, ist bekannt (ARN). Die Rolle, Gruppe oder der Benutzer existiert schon oder wird gleich danach angelegt, siehe [rolle-fuer-ec2-mit-instance-profile.md](rolle-fuer-ec2-mit-instance-profile.md) und [benutzer-und-gruppe-anlegen.md](benutzer-und-gruppe-anlegen.md).

## Schritte in der Konsole

1. IAM öffnen, links **Policies**, dann **Create policy**.
2. Im **Policy editor** auf **JSON** umschalten und die Policy einfügen (Vorlagen unter `Policy/`).
3. Warnungen und Fehler der Policy-Prüfung unten beheben, dann **Next**.
4. **Policy name** eintragen, z. B. `report-bucket-lesen`. **Create policy**.
5. Anhängen: in **Policies** den Radio-Button vor der Policy wählen, **Actions** → **Attach**, Rolle, Gruppe oder Benutzer ankreuzen, **Attach policy**.
6. Inline-Policy statt managed Policy: Rolle oder Benutzer öffnen, Reiter **Permissions**, **Add permissions** → **Create inline policy**.

## Schritte mit der CLI

Beispiel: Lesen aus dem Bucket `firma-reports`.

```bash
# 1. Policy-Datei schreiben
cat > report-bucket-lesen.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListBucket",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::firma-reports"
    },
    {
      "Sid": "GetObjects",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::firma-reports/*"
    }
  ]
}
EOF

# 2. Policy anlegen, ARN merken
POLICY_ARN=$(aws iam create-policy \
  --policy-name report-bucket-lesen \
  --policy-document file://report-bucket-lesen.json \
  --query Policy.Arn --output text)
echo "$POLICY_ARN"   # arn:aws:iam::111122223333:policy/report-bucket-lesen

# 3a. An eine Rolle haengen
aws iam attach-role-policy --role-name report-rolle --policy-arn "$POLICY_ARN"

# 3b. oder an eine Gruppe
aws iam attach-group-policy --group-name entwickler --policy-arn "$POLICY_ARN"

# 3c. oder an einen Benutzer (nur wenn die Aufgabe es so will)
aws iam attach-user-policy --user-name dev-benutzer1 --policy-arn "$POLICY_ARN"
```

Policy später ändern: Eine managed Policy wird nicht überschrieben, sondern bekommt eine neue Version. Laut CLI-Hilfe sind höchstens fünf Versionen erlaubt, danach muss eine alte gelöscht werden.

```bash
# Neue Version einspielen und gleich aktiv setzen
aws iam create-policy-version \
  --policy-arn "$POLICY_ARN" \
  --policy-document file://report-bucket-lesen.json \
  --set-as-default

# Versionen anzeigen
aws iam list-policy-versions --policy-arn "$POLICY_ARN"
```

Alternative Inline-Policy (hängt fest an genau einer Rolle, keine eigene ARN):

```bash
aws iam put-role-policy \
  --role-name report-rolle \
  --policy-name report-bucket-lesen-inline \
  --policy-document file://report-bucket-lesen.json
```

## Prüfen, ob es geht

```bash
# Haengt die Policy an der Rolle?
aws iam list-attached-role-policies --role-name report-rolle
# erwartet: report-bucket-lesen mit der ARN von oben

# Welchen Inhalt hat die aktive Version?
VERSION=$(aws iam get-policy --policy-arn "$POLICY_ARN" --query Policy.DefaultVersionId --output text)
aws iam get-policy-version --policy-arn "$POLICY_ARN" --version-id "$VERSION"
```

Ob die Rechte wirklich greifen: [policy-mit-simulator-pruefen.md](policy-mit-simulator-pruefen.md).

## Typische Fehler

- `AccessDenied` bei `s3:ListBucket`, obwohl die Policy hängt → `ListBucket` braucht die Bucket-ARN ohne `/*`, `GetObject` die Objekt-ARN mit `/*` → zwei Statements wie oben.
- Bewertung zieht ab wegen zu breiter Rechte (`"Action": "dynamodb:*"`, `"Resource": "*"`) → Aktionen einzeln nennen, Resource auf die konkrete ARN setzen.
- SSE-KMS-Bucket: Lesen geht trotz `s3:GetObject` nicht → es fehlt `kms:Decrypt` auf die Key-ARN. Ein Alias geht dort nicht als Resource, es muss die Key-ARN sein.
- Rolle wurde erst nach der Ressource gebaut, die sie braucht (Instanz, Lambda) → Rolle und Policy immer zuerst anlegen, dann die Ressource.
- `create-policy-version` scheitert → die Policy hat schon fünf Versionen → alte Version mit `delete-policy-version` löschen.
- JSON-Fehler beim Einfügen in der Konsole → meistens fehlendes Komma zwischen Statements oder ein Komma zu viel am Ende.

## Aufräumen

Zuerst überall abhängen, dann nicht-aktive Versionen löschen, dann die Policy:

```bash
aws iam detach-role-policy --role-name report-rolle --policy-arn "$POLICY_ARN"
aws iam detach-group-policy --group-name entwickler --policy-arn "$POLICY_ARN"
aws iam list-policy-versions --policy-arn "$POLICY_ARN" --query 'Versions[?IsDefaultVersion==`false`].VersionId' --output text
aws iam delete-policy-version --policy-arn "$POLICY_ARN" --version-id v1   # fuer jede nicht-aktive Version
aws iam delete-policy --policy-arn "$POLICY_ARN"
```

## Passende Policys

- [../../Policy/grundlagen/policy-aufbau.md](../../Policy/grundlagen/policy-aufbau.md)
- [../../Policy/grundlagen/arn-aufbau.md](../../Policy/grundlagen/arn-aufbau.md)
- [../../Policy/grundlagen/condition-operatoren.md](../../Policy/grundlagen/condition-operatoren.md)
- [../../Policy/s3/s3-nur-lesen-mit-liste.md](../../Policy/s3/s3-nur-lesen-mit-liste.md)
- [../../Policy/secrets-ssm-kms/kms-key-nutzen.md](../../Policy/secrets-ssm-kms/kms-key-nutzen.md)
- [../../Policy/iam/nur-eine-region.md](../../Policy/iam/nur-eine-region.md)
- [../../Policy/iam/permission-boundary.md](../../Policy/iam/permission-boundary.md)
