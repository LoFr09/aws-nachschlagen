[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Eigenes Command-Dokument schreiben

**Dienst:** SSM Run Command · **Stichwörter:** ssm dokument, command document, schemaVersion 2.2, aws:runShellScript, create-document, send-command, parameter, interpolationType, wiederverwendbares skript

## Ziel
Das Dokument `Firma-WebserverInstallieren` installiert Apache und schreibt einen Titel, den man beim Start mitgibt.

## Voraussetzungen
Amazon-Linux-Instanz, in SSM **Online**: [Session Manager statt SSH](session-manager-statt-ssh.md).

## Schritte in der Konsole
1. Systems Manager → **Documents** → **Create command or session**.
2. **Name:** `Firma-WebserverInstallieren`.
3. **Document type:** **Command**.
4. **Content:** **YAML** wählen, `dokument.yaml` (unten) einfügen.
5. **Create document**.
6. Reiter **Owned by me** → Dokument öffnen → **Run command**.
7. **Titel** eintragen, Instanz wählen → **Run**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
INSTANZ=i-0123456789abcdef0   # eigene Instance ID
DOKUMENT=Firma-WebserverInstallieren

# 1. Dokument schreiben
cat > dokument.yaml <<'EOF'
schemaVersion: "2.2"
description: Apache installieren und Startseite schreiben
parameters:
  Titel:
    type: String
    description: Titel der Startseite
    default: Hallo
    allowedPattern: "^[a-zA-Z0-9 _-]{1,50}$"
mainSteps:
  - action: aws:runShellScript
    name: webserver
    inputs:
      runCommand:
        - set -e
        - dnf install -y httpd
        - echo '<h1>{{ Titel }}</h1>' > /var/www/html/index.html
        - systemctl enable --now httpd
EOF

# 2. Anlegen
aws ssm create-document --name $DOKUMENT \
  --document-type Command --document-format YAML \
  --content file://dokument.yaml

# 3. Ausführen
BEFEHL=$(aws ssm send-command --document-name $DOKUMENT \
  --targets Key=InstanceIds,Values=$INSTANZ \
  --parameters '{"Titel":["Shop Test"]}' \
  --query Command.CommandId --output text)
```
`allowedPattern` nicht weglassen, sonst kann man über den Parameter fremde Befehle einschleusen.

Später ändern: `dokument.yaml` anpassen, dann:
```bash
VERSION=$(aws ssm update-document --name $DOKUMENT --document-format YAML \
  --content file://dokument.yaml --document-version '$LATEST' \
  --query DocumentDescription.DocumentVersion --output text)
aws ssm update-document-default-version --name $DOKUMENT --document-version $VERSION
```

## Prüfen, ob es geht
```bash
aws ssm wait command-executed --command-id $BEFEHL --instance-id $INSTANZ
aws ssm get-command-invocation --command-id $BEFEHL --instance-id $INSTANZ \
  --query '[Status,StandardErrorContent]'
```
Erwartet: `Success`. Auf der Instanz liefert `curl localhost` die Zeile `<h1>Shop Test</h1>`.

## Typische Fehler
- `InvalidDocumentContent` → YAML-Einrückung oder `schemaVersion` falsch. Sie muss in Anführungszeichen stehen.
- Änderung wirkt nicht → neue Version ist noch nicht Default-Version.
- `DuplicateDocumentContent` → Inhalt ist unverändert.
- Parameter abgelehnt → passt nicht zu `allowedPattern`.
- `dnf` hängt → private Instanz ohne Weg zu den Paketen (NAT Gateway oder S3-Endpoint).

## Aufräumen
```bash
aws ssm send-command --document-name AWS-RunShellScript \
  --targets Key=InstanceIds,Values=$INSTANZ \
  --parameters '{"commands":["systemctl stop httpd","dnf remove -y httpd","rm -f /var/www/html/index.html"]}'
aws ssm delete-document --name $DOKUMENT
```

## Mehr dazu
- AWS: [Dokument in der Konsole anlegen](https://docs.aws.amazon.com/systems-manager/latest/userguide/create-ssm-console.html), [Inhalt schreiben](https://docs.aws.amazon.com/systems-manager/latest/userguide/documents-creating-content.html)
- [Run Command](run-command-ausfuehren.md)
- [Regelmässig ausführen](state-manager-association.md)
