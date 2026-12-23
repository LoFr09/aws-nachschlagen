[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Zustand immer wieder herstellen (State Manager)

**Dienst:** SSM State Manager · **Stichwörter:** association, state manager, regelmässig ausführen, zeitplan, create-association, cron, rate, tag target, soll-zustand, AWS-RunShellScript, start-associations-once

## Ziel
Auf allen Instanzen mit Tag `Umgebung=test` wird Apache alle 30 Minuten installiert und gestartet, falls er fehlt oder steht. Neue Instanzen mit diesem Tag kommen automatisch dazu.

## Voraussetzungen
- Instanzen in SSM **Online**: [Session Manager statt SSH](session-manager-statt-ssh.md).
- Tag `Umgebung=test` an den Instanzen.

## Schritte in der Konsole
1. Systems Manager → **State Manager** → **Create association**.
2. **Name:** `webserver-laeuft`.
3. **Document:** `AWS-RunShellScript`.
4. **Parameters** → **Commands:** die zwei Befehle aus `befehle.json` (unten).
5. **Targets:** Tags wählen, `Umgebung` = `test`.
6. **Specify schedule:** **On Schedule** → **Rate** → 30 Minuten.
7. **Create Association**. Sie läuft sofort zum ersten Mal.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
INSTANZ=i-0123456789abcdef0   # eigene Instance ID
aws ec2 create-tags --resources $INSTANZ --tags Key=Umgebung,Value=test

cat > befehle.json <<'EOF'
{
  "commands": [
    "rpm -q httpd || dnf install -y httpd",
    "systemctl enable --now httpd"
  ]
}
EOF

ASSOC_ID=$(aws ssm create-association --association-name webserver-laeuft \
  --name AWS-RunShellScript --parameters file://befehle.json \
  --targets Key=tag:Umgebung,Values=test \
  --schedule-expression "rate(30 minutes)" \
  --query AssociationDescription.AssociationId --output text)
```
Mit fester Zeit: `cron(0 2 ? * SUN *)` (Sonntag 02:00 UTC).

## Prüfen, ob es geht
```bash
aws ssm describe-association-executions --association-id $ASSOC_ID \
  --query 'AssociationExecutions[].[CreatedTime,Status]' --output table
```
Erwartet: `Success`. Gegenprobe: auf der Instanz `sudo systemctl stop httpd`, dann die Association sofort starten:
```bash
aws ssm start-associations-once --association-ids $ASSOC_ID
```
Kurz danach zeigt `systemctl is-active httpd` wieder `active`.

## Typische Fehler
- Kein Lauf sichtbar → keine Instanz trägt den Tag. Gross- und Kleinschreibung zählt.
- `InvalidSchedule` → kürzer als 30 Minuten geht nicht.
- Läuft zur falschen Zeit → der Zeitplan ist in UTC.
- `Failed` → Ausgabe ansehen: Systems Manager → **State Manager** → Association → **Execution history**.

## Aufräumen
```bash
aws ssm delete-association --association-id $ASSOC_ID
aws ec2 delete-tags --resources $INSTANZ --tags Key=Umgebung
```
Apache bleibt auf der Instanz installiert.

## Mehr dazu
- AWS: [Association anlegen](https://docs.aws.amazon.com/systems-manager/latest/userguide/state-manager-associations-creating.html), [Cron und Rate](https://docs.aws.amazon.com/systems-manager/latest/userguide/reference-cron-and-rate-expressions.html)
- [Eigenes Command-Dokument](eigenes-command-dokument.md)
- [Nur in einem Zeitfenster ausführen](maintenance-window-anlegen.md)
