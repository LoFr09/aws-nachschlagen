[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Credential Report und letzte Nutzung

**Dienst:** IAM · **Stichwörter:** credential report, audit, letzte nutzung, last accessed, unbenutzte benutzer, mfa fehlt, alter schlüssel, password_last_used, access_key_1_last_used_date, get-service-last-accessed-details, zu viele rechte

## Ziel
Sehen, wer kein MFA hat, welche Schlüssel alt oder unbenutzt sind und welche Dienste eine Rolle wirklich benutzt.

## Voraussetzungen
Rechte: `iam:GenerateCredentialReport`, `iam:GetCredentialReport`, `iam:GenerateServiceLastAccessedDetails`, `iam:GetServiceLastAccessedDetails`.

## Schritte in der Konsole
1. IAM → **Credential report** → **Download Report** → CSV öffnen.
2. Letzte Nutzung: **Roles**, **Users** oder **Policies** → Eintrag öffnen → Tab **Last Accessed**.
3. Dienste ohne Zugriff kannst du aus der Policy entfernen.

## Schritte mit der CLI
```bash
# 1. Report erzeugen. Wiederholen, bis COMPLETE kommt
aws iam generate-credential-report
sleep 5
aws iam get-credential-report --query Content --output text | base64 -d > report.csv

# 2. Passwort ja, MFA nein. Gilt auch für Root
python3 - <<'EOF'
import csv
for z in csv.DictReader(open("report.csv")):
    if z["password_enabled"].lower() != "false" and z["mfa_active"].lower() == "false":
        print("kein MFA:", z["user"])
EOF

# 3. Aktive Schlüssel mit Alter und letzter Nutzung
python3 - <<'EOF'
import csv
from datetime import datetime, timezone
for z in csv.DictReader(open("report.csv")):
    for n in ("1", "2"):
        if z[f"access_key_{n}_active"].lower() == "true":
            seit = datetime.fromisoformat(z[f"access_key_{n}_last_rotated"].replace("Z", "+00:00"))
            tage = (datetime.now(timezone.utc) - seit).days
            print(z["user"], f"Key {n}:", tage, "Tage alt, benutzt:", z[f"access_key_{n}_last_used_date"])
EOF

# 4. Welche Dienste benutzt eine Rolle wirklich?
ROLLE_ARN=arn:aws:iam::111122223333:role/lambda-report-rolle
JOB_ID=$(aws iam generate-service-last-accessed-details --arn $ROLLE_ARN \
  --query JobId --output text)
sleep 5
aws iam get-service-last-accessed-details --job-id $JOB_ID \
  --query 'ServicesLastAccessed[].[ServiceName,LastAuthenticated]' --output table
```

## Prüfen, ob es geht
```bash
head -3 report.csv | cut -c1-120
```
Erwartet: Kopfzeile mit `user,arn,user_creation_time…`, danach `<root_account>`. In Schritt 4 heisst `None`: im Zeitraum nie benutzt.

## Typische Fehler
- `ReportNotPresent` oder `ReportInProgress` → noch nicht fertig → `generate-credential-report` wiederholen, warten.
- Neuer Benutzer fehlt im Report → ein neuer Report entsteht höchstens alle 4 Stunden → `aws iam list-users`.
- Schritt 4 leer → Job noch `IN_PROGRESS` → Befehl wiederholen.
- `iam:PassRole` fehlt bei der letzten Nutzung → wird nicht erfasst, nicht deshalb entfernen.

## Aufräumen
```bash
rm report.csv
```
In AWS nichts, es wurde nur gelesen.

## Mehr dazu
- [AWS: Credential Report](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_getting-report.html)
- [AWS: Last accessed](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_last-accessed.html)
- [MFA einschalten](mfa-fuer-benutzer-aktivieren.md)
- [Zugriffsschlüssel wechseln](zugriffsschluessel-wechseln.md)
