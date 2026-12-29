[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Hosted Zone exportieren und in eine neue Zone kopieren

**Dienst:** Route 53 · **Stichwörter:** route53, export, backup, sichern, zone kopieren, zone migrieren, anderes konto, jq, list-resource-record-sets, change-batch, import, zonendatei

## Ziel
Alle Einträge einer Zone (Verzeichnis der DNS-Einträge) sichern und in eine zweite Zone kopieren, z. B. in ein anderes Konto.

Die Konsole hat keinen Export. Darum brauchst du CloudShell (Terminal in der Konsole). Bei wenigen Einträgen ist Abschreiben mit **Create record** schneller.

## Schritte in der Konsole
1. Neues Konto: Route 53 → **Create hosted zone** → `example.com` → erstellen. **Hosted zone ID** kopieren.
2. Altes Konto: ID der alten Zone kopieren.
3. Altes Konto: CloudShell öffnen, beide IDs einsetzen und ausführen:
```bash
ALT=Z0123456789ABCDEFGHIJ
NEU=Z9876543210ZYXWVUTSRQ
aws route53 list-resource-record-sets --hosted-zone-id $ALT --output json > zone-export.json
jq --arg zone "example.com." --arg alt "$ALT" --arg neu "$NEU" '
  { Changes: [ .ResourceRecordSets
      | map(select((.Name == $zone and (.Type == "NS" or .Type == "SOA")) | not))
      | map(if .AliasTarget.HostedZoneId == $alt then .AliasTarget.HostedZoneId = $neu else . end)
      | sort_by(.AliasTarget != null) | .[]
      | { Action: "CREATE", ResourceRecordSet: . } ] }' zone-export.json > zone-import.json
```
4. Anderes Konto: **Actions** → **Download file** → `zone-import.json`. Im neuen Konto CloudShell → **Actions** → **Upload file**.
5. Neues Konto, neue ID einsetzen:
```bash
aws route53 change-resource-record-sets --hosted-zone-id Z9876543210ZYXWVUTSRQ \
  --change-batch file://zone-import.json
```
6. Beim Registrar die [Name Server umstellen](domain-extern-registriert-nameserver-umstellen.md).

`zone-export.json` ist deine Sicherung.

## Prüfen
Beide Zonen nebeneinander öffnen. Gleiche Einträge, nur NS und SOA sind anders.

## Typische Fehler
- `already exists` → Import lief schon. In der Datei `CREATE` durch `UPSERT` ersetzen.
- Alias-Ziel nicht gefunden → es steht weiter unten in der Datei. Nach oben schieben.
- Zu gross → höchstens 1000 Einträge pro Datei.
- Health Checks → im neuen Konto neu anlegen und `HealthCheckId` ersetzen.

## Aufräumen
Alte Zone erst zwei Tage nach dem Umstellen löschen. Jede Zone kostet pro Monat.

## Mehr dazu
[Route 53 einfach erklärt](einfach-erklaert.md) · [AWS: Zone umziehen](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-migrating.html)
