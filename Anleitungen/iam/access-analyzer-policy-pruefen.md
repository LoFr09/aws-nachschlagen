[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Policy mit dem Access Analyzer prüfen

**Dienst:** IAM Access Analyzer · **Stichwörter:** access analyzer, validate-policy, policy prüfen, findings, SECURITY_WARNING, ERROR, INVALID_ACTION, PASS_ROLE_WITH_STAR_IN_RESOURCE, tippfehler in policy, zu viele rechte

## Ziel
Eine Policy **vor** dem Anhängen auf Tippfehler und zu weite Rechte prüfen. Ob ein Benutzer etwas wirklich darf, zeigt der [Policy Simulator](policy-mit-simulator-pruefen.md).

## Voraussetzungen
Recht `access-analyzer:ValidatePolicy`. Einen Analyzer musst du dafür nicht anlegen.

## Schritte in der Konsole
1. IAM → **Policies** → **Create policy** (oder bestehende öffnen → **Edit**).
2. **JSON** wählen, Policy einfügen.
3. Unten die Tabs **Security**, **Errors**, **Warnings**, **Suggestions** ansehen.
4. **Learn more** beim Eintrag zeigt die Lösung.
5. Korrigieren, bis **Errors** und **Security** auf 0 stehen → **Next** → Name → **Create policy** (bestehende: **Save changes**).

**Check for new access** kostet pro Prüfung. Die Tabs aus Schritt 3 reichen.

## Schritte mit der CLI
```bash
# 1. Policy mit zwei Fehlern: s3:GetObjekt gibt es nicht, PassRole ist zu weit
cat > pruefen.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:GetObjekt", "Resource": "arn:aws:s3:::daten-bucket/*" },
    { "Effect": "Allow", "Action": "iam:PassRole", "Resource": "*" }
  ]
}
EOF

# 2. Prüfen
aws accessanalyzer validate-policy --region eu-central-1 \
  --policy-type IDENTITY_POLICY --policy-document file://pruefen.json \
  --query 'findings[].[findingType,issueCode,findingDetails]' --output table
```
Typ richtig wählen:

| Policy | `--policy-type` |
|---|---|
| an Benutzer, Gruppe, Rolle | `IDENTITY_POLICY` |
| Bucket, Queue, Topic, Key, Trust Policy | `RESOURCE_POLICY` |
| SCP | `SERVICE_CONTROL_POLICY` |

Bei einer Bucket Policy zusätzlich `--validate-policy-resource-type AWS::S3::Bucket` angeben.

## Prüfen, ob es geht
Schritt 2 zeigt `ERROR INVALID_ACTION` und `SECURITY_WARNING PASS_ROLE_WITH_STAR_IN_RESOURCE`. Korrigierte Fassung:
```bash
cat > pruefen.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:GetObject", "Resource": "arn:aws:s3:::daten-bucket/*" },
    {
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::111122223333:role/lambda-report-rolle"
    }
  ]
}
EOF
aws accessanalyzer validate-policy --region eu-central-1 \
  --policy-type IDENTITY_POLICY --policy-document file://pruefen.json \
  --query 'findings[].[findingType,issueCode]' --output text
```
Erwartet: keine Ausgabe mehr mit `ERROR` oder `SECURITY_WARNING`.

## Typische Fehler
- Keine Findings, Zugriff geht trotzdem nicht → geprüft wird nur die Schreibweise → [Policy Simulator](policy-mit-simulator-pruefen.md).
- `Missing principal` bei einer Bucket Policy → falscher Typ → `RESOURCE_POLICY`.
- `AccessDenied` → Recht `access-analyzer:ValidatePolicy` fehlt.
- `SUGGESTION` und `WARNING` → nur Hinweise, die Policy geht trotzdem.

## Aufräumen
```bash
rm pruefen.json
```
In AWS nichts, es wurde nur gelesen.

## Mehr dazu
- [AWS: Policies validieren](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-policy-validation.html)
- [AWS: Alle Meldungen mit Lösung](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-reference-policy-checks.html)
- [Aufbau einer Policy](../../Policy/grundlagen/policy-aufbau.md)
