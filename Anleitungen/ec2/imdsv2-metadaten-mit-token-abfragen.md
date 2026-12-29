[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# IMDSv2: Metadaten mit Token abfragen (Instance-ID, AZ, IP)

**Dienst:** EC2 · **Stichwörter:** imdsv2, imds, instance metadata, metadaten, token, put, 169.254.169.254, instance-id, http-tokens required, 401 unauthorized, curl, hop limit

## Ziel
Eine Instanz (virtueller Server) fragt nach ihren eigenen Daten, zum Beispiel ihrer ID. Bei IMDSv2 geht das in zwei Schritten: zuerst ein Token (Zutrittscode) holen, dann damit fragen.

## Schritte in der Konsole
**Nur noch IMDSv2 erlauben:**
1. EC2 → **Instances** → Instanz markieren.
2. **Actions** → **Instance settings** → **Modify instance metadata options**.
3. Metadata auf «Enable», IMDSv2 auf «Required» → speichern.

Bei einer neuen Instanz: **Advanced details** → **Metadata version** → «V2 only (token required)».

**Daten abfragen:**
1. Instanz markieren → **Connect** → **Session Manager** → **Connect** ([Voraussetzungen](../ssm/session-manager-statt-ssh.md)).
2. Eingeben:
```bash
# 1. Token holen, gültig 21600 Sekunden (6 Stunden)
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
# 2. Mit dem Token fragen
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/instance-id
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ende der Adresse ändern |
|---|---|
| Availability Zone (Rechenzentrum) | `placement/availability-zone` |
| private IP | `local-ipv4` |
| öffentliche IP | `public-ipv4` |
| Instanztyp | `instance-type` |

Im Startskript: [fertiges Beispiel](webserver-mit-user-data-und-imdsv2.md).

## Prüfen
1. Der Befehl zeigt eine ID wie `i-0abc…`.
2. EC2 → Instanz öffnen: Bei **IMDSv2** steht `Required`.

## Typische Fehler
- `401` → Token fehlt oder ist abgelaufen. Mit `echo $TOKEN` prüfen und neu holen.
- `400` oder `405` → Beim Holen fehlt `-X PUT` oder der Header mit `-ttl-seconds`.
- `403` → Metadata steht auf «Disabled», oder im Token-Pfad fehlt `latest`.
- Nur im Container kommt keine Antwort → Neue Instanz mit **Metadata response hop limit** `2` starten.

## Aufräumen
Nichts angelegt. Die Instanz kostet, solange sie läuft.

## Mehr dazu
[EC2 einfach erklärt](einfach-erklaert.md) · [AWS: IMDSv2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-metadata-v2-how-it-works.html) · [AWS: Fehlercodes](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instancedata-data-retrieval.html)
