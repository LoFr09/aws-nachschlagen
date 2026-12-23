[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Hosted Zone exportieren und in eine neue Zone kopieren

**Dienst:** Route 53 · **Stichwörter:** route53, export, backup, sichern, zone kopieren, zone migrieren, anderes konto, jq, list-resource-record-sets, change-batch, import, zonendatei

## Ziel
Alle Einträge einer Zone als Datei sichern und in eine zweite Zone mit demselben Namen übernehmen, z. B. in einem anderen Konto.

Route 53 kann keine Zonendatei exportieren. Der Weg geht über die CLI und `jq`.

## Voraussetzungen
- `jq` installiert (in der CloudShell vorhanden).
- Bei zwei Konten: CLI-Profile `konto-alt` und `konto-neu`.

## Schritte in der Konsole
Export gibt es in der Konsole nicht. Bei wenigen Einträgen: neue Zone anlegen und die Einträge mit **Create record** abschreiben.

## Schritte mit der CLI
Bei zwei Konten an Schritt 1 `--profile konto-alt`, an Schritt 2 und 4 `--profile konto-neu` anhängen.
```bash
# 1. Export (das ist auch das Backup)
ALT=$(aws route53 list-hosted-zones-by-name --dns-name example.com \
  --query 'HostedZones[0].Id' --output text)
ALT=${ALT##*/}
aws route53 list-resource-record-sets --hosted-zone-id $ALT --output json > zone-export.json

# 2. Neue Zone
NEU=$(aws route53 create-hosted-zone --name example.com \
  --caller-reference "kopie-$(date +%s)" --query HostedZone.Id --output text)
NEU=${NEU##*/}

# 3. Umbauen: NS und SOA der Zone weglassen, eigene Alias-Ziele umhängen, Alias ans Ende
jq --arg zone "example.com." --arg alt "$ALT" --arg neu "$NEU" '
  { Changes: [ .ResourceRecordSets
      | map(select((.Name == $zone and (.Type == "NS" or .Type == "SOA")) | not))
      | map(if .AliasTarget.HostedZoneId == $alt then .AliasTarget.HostedZoneId = $neu else . end)
      | sort_by(.AliasTarget != null)
      | .[]
      | { Action: "CREATE", ResourceRecordSet: . } ] }' zone-export.json > zone-import.json
jq '.Changes | length' zone-import.json

# 4. Import
CHANGE_ID=$(aws route53 change-resource-record-sets --hosted-zone-id $NEU \
  --change-batch file://zone-import.json --query ChangeInfo.Id --output text)
aws route53 wait resource-record-sets-changed --id $CHANGE_ID
```
Danach beim Registrar die Name Server der neuen Zone eintragen: [Name Server umstellen](domain-extern-registriert-nameserver-umstellen.md).

## Prüfen, ob es geht
```bash
aws route53 list-resource-record-sets --hosted-zone-id $NEU --output json > zone-neu.json
diff <(jq -S '[.ResourceRecordSets[] | select(.Type != "NS" and .Type != "SOA")]' zone-export.json) \
     <(jq -S '[.ResourceRecordSets[] | select(.Type != "NS" and .Type != "SOA")]' zone-neu.json) \
  && echo gleich
```
Erwartet: `gleich`. Nur Alias-Records auf die eigene Zone dürfen sich in der `HostedZoneId` unterscheiden.

## Typische Fehler
- `InvalidChangeBatch … already exists` → der Import lief schon einmal. `CREATE` in `zone-import.json` durch `UPSERT` ersetzen.
- Alias-Ziel nicht gefunden → ein Alias zeigt auf einen anderen Alias, der weiter unten steht. In der Datei nach oben schieben.
- Import zu gross → höchstens 1000 Einträge pro Datei. Aufteilen.
- Health Checks stimmen nicht → im neuen Konto neu anlegen und `HealthCheckId` ersetzen.
- DNS-Änderungen fehlen → nach dem Export wurde die alte Zone noch geändert. Während des Umzugs nichts ändern.

## Aufräumen
Neue Zone wieder löschen (die alte bleibt):
```bash
sed 's/"CREATE"/"DELETE"/' zone-import.json > zone-delete.json
aws route53 change-resource-record-sets --hosted-zone-id $NEU --change-batch file://zone-delete.json
aws route53 delete-hosted-zone --id $NEU
```
Nach einem echten Umzug die alte Zone erst löschen, wenn die Name Server seit zwei Tagen umgestellt sind.

## Mehr dazu
- AWS: [Hosted Zone in ein anderes Konto umziehen](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-migrating.html)
- [TTL vor dem Umzug senken](ttl-vor-umzug-senken.md)
- [Policy: DNS-Einträge ändern](../../Policy/route53/route53-eintraege-aendern.md)
