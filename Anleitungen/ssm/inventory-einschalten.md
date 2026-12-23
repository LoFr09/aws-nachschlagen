[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Inventar einschalten: welche Software ist wo installiert?

**Dienst:** SSM Inventory · **Stichwörter:** inventory, inventar, AWS-GatherSoftwareInventory, installierte software, version, list-inventory-entries, get-inventory, association

## Ziel
Sehen, welche Programme und Versionen auf allen Instanzen installiert sind.

## Voraussetzungen
Instanzen in SSM **Online**: [Session Manager statt SSH](session-manager-statt-ssh.md).

## Schritte in der Konsole
1. Systems Manager → **Inventory** → **Setup Inventory**.
2. **Targets:** alle Instanzen im Konto.
3. **Schedule:** jeden Tag.
4. **Parameters:** gewünschte Arten einschalten.
5. **Setup Inventory**.
6. Ergebnis: **Fleet Manager** → Instanz öffnen → **Inventory**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
INSTANZ=i-0123456789abcdef0   # eigene Instance ID

ASSOC_ID=$(aws ssm create-association --association-name inventar \
  --name AWS-GatherSoftwareInventory \
  --targets "Key=InstanceIds,Values=*" \
  --schedule-expression "rate(1 day)" \
  --parameters applications=Enabled,awsComponents=Enabled,networkConfig=Enabled,services=Enabled,instanceDetailedInformation=Enabled \
  --query AssociationDescription.AssociationId --output text)
```

## Prüfen, ob es geht
Nach einigen Minuten:
```bash
# Alle Programme einer Instanz
aws ssm list-inventory-entries --instance-id $INSTANZ \
  --type-name AWS:Application \
  --query 'Entries[].[Name,Version]' --output table | head -20

# Auf welchen Instanzen ist openssl installiert?
aws ssm get-inventory \
  --filters Key=AWS:Application.Name,Values=openssl,Type=Equal \
  --query 'Entities[].Id'
```
Erwartet: Liste mit Paketen, dann die Instance IDs.

## Typische Fehler
- Leere Liste → erste Sammlung läuft noch. Status: `aws ssm describe-association-executions --association-id $ASSOC_ID`.
- Association `Failed` → die Instanz hat schon eine andere Inventory-Association. Nur eine pro Instanz ist erlaubt.
- Mit Run Command gestartet → geht nicht, das Dokument läuft nur als Association.
- Neue Software fehlt → erst nach der nächsten Sammlung sichtbar.

## Aufräumen
```bash
aws ssm delete-association --association-id $ASSOC_ID
```

## Mehr dazu
- AWS: [Inventory einrichten](https://docs.aws.amazon.com/systems-manager/latest/userguide/inventory-collection.html), [mit der CLI](https://docs.aws.amazon.com/systems-manager/latest/userguide/inventory-collection-cli.html)
- [State Manager](state-manager-association.md)
