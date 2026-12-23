[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler)

# IMDSv2: Metadaten mit Token abfragen (Instance-ID, AZ, IP)

**Dienst:** EC2 · **Stichwörter:** imdsv2, imds, instance metadata, metadaten, token, put, 169.254.169.254, instance-id, http-tokens required, 401 unauthorized, curl, hop limit

## Ziel
Auf der Instanz die eigenen Metadaten (z. B. die Instance-ID) lesen, wenn IMDSv2 auf «required» steht. Das geht nur in zwei Schritten: erst ein Token holen, dann mit dem Token fragen.

### So funktioniert der Zweischritt

Stell dir den Metadatendienst wie einen Schalter mit Nummernzettel vor. Du darfst erst fragen, wenn du einen Zettel hast.

**Schritt 1 – Token holen.** Eine `PUT`-Anfrage an `http://169.254.169.254/latest/api/token`. Im Header sagst du, wie lange das Token gelten soll:
`X-aws-ec2-metadata-token-ttl-seconds: 21600`.
21600 Sekunden sind 6 Stunden, das ist das Maximum, das Minimum ist 1 Sekunde. Die Antwort ist das Token, ein langer Text. Den speicherst du in der Variable `TOKEN`.

**Schritt 2 – Mit dem Token fragen.** Eine normale `GET`-Anfrage an `http://169.254.169.254/latest/meta-data/<was-du-willst>`. Jetzt heisst der Header anders, **ohne** `-ttl-seconds`:
`X-aws-ec2-metadata-token: $TOKEN`.

Die zwei Header-Namen verwechselt man leicht:

| Schritt | Methode | Adresse | Header |
|---|---|---|---|
| 1 Token holen | `PUT` (`curl -X PUT`) | `/latest/api/token` | `X-aws-ec2-metadata-token-ttl-seconds: 21600` |
| 2 Daten lesen | `GET` (curl ohne `-X`) | `/latest/meta-data/...` | `X-aws-ec2-metadata-token: $TOKEN` |

Merksatz: **Beim Holen sagst du die Dauer (ttl-seconds), beim Fragen zeigst du das Token.**

Was AWS dazu festhält:
- Ohne gültiges Token oder mit abgelaufenem Token gibt es `401 - Unauthorized`.
- Das Token gilt nur auf der Instanz, auf der es geholt wurde.
- Ein Token kann bis zum Ablauf mehrfach verwendet werden. Im Skript also einmal holen, dann für alle Abfragen benutzen.
- Der Token-Pfad muss `/latest/api/token` sein. Ein Pfad mit Versionsnummer gibt `403 Forbidden`.
- Schlägt das Token-Holen fehl, steht in `TOKEN` eine Fehlermeldung statt eines Tokens, und alle folgenden Abfragen scheitern. Deshalb im Zweifel `$TOKEN` ausgeben.
- Die Antwort auf das `PUT` hat standardmässig ein Hop Limit von 1. In Containern auf der Instanz reicht das manchmal nicht, dann Hop Limit 2 setzen.

Quellen:
- AWS, «Use the Instance Metadata Service to access instance metadata»: <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-metadata-v2-how-it-works.html> (abgerufen 04.12.2026)
- AWS, «Access instance metadata for an EC2 instance» (Fehlercodes): <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instancedata-data-retrieval.html> (abgerufen 04.12.2026)

## Voraussetzungen
- Eine laufende Instanz, auf der du Befehle ausführen kannst (User Data, Session Manager oder Run Command): [../ssm/session-manager-statt-ssh.md](../ssm/session-manager-statt-ssh.md)

## Schritte in der Konsole
Die Abfrage selbst läuft auf der Instanz, nicht in der Konsole. In der Konsole prüfst oder setzt du nur die Einstellung:
1. EC2 → **Instances** → Instanz wählen. Im Detail steht **IMDSv2**: `Required` oder `Optional`.
2. Ändern: **Actions** → **Instance settings** → **Modify instance metadata options**. Metadata auf «Enable», IMDSv2 auf «Required».
3. Beim Neustart einer Instanz: im Launch-Assistenten unter **Advanced details** → **Metadata version** «V2 only (token required)».

## Schritte mit der CLI
Auf der Instanz (Session Manager, Run Command oder User Data):
```bash
# Schritt 1: Token holen (PUT, Header mit Gültigkeitsdauer)
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")

# Schritt 2: Mit dem Token Werte lesen (GET, Header mit dem Token)
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/placement/availability-zone
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/local-ipv4
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/public-ipv4
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-type

# Übersicht: was es alles gibt
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/
```

In einem Skript den Wert in eine Variable und dann in eine Datei schreiben:
```bash
INSTANCE_ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/instance-id)
echo "<h1>$INSTANCE_ID</h1>" > /var/www/html/index.html
```

Von deinem Rechner aus (nicht auf der Instanz) IMDSv2 erzwingen und prüfen:
```bash
aws ec2 modify-instance-metadata-options --instance-id "$INSTANCE_ID" \
  --http-tokens required --http-endpoint enabled

aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[].Instances[].MetadataOptions'
```

## Prüfen, ob es geht
```bash
# Auf der Instanz: muss die ID ausgeben, z. B. i-0abc...
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id; echo

# Gegenprobe: ohne Token (IMDSv1). Bei «required» kommt keine ID, sondern 401
curl -s -o /dev/null -w "%{http_code}\n" http://169.254.169.254/latest/meta-data/instance-id
```
Erwartet: erste Zeile die Instance-ID, zweite Zeile `401`. Von aussen: `HttpTokens` ist `required`.

## Typische Fehler
- Ausgabe leer oder `401` → Schritt 1 vergessen oder Token-Variable leer → `echo $TOKEN` prüfen, Token neu holen.
- `405` oder kein Token → beim Holen `-X PUT` vergessen (curl schickt sonst GET).
- `400` → `PUT` ohne den Header `X-aws-ec2-metadata-token-ttl-seconds`.
- `401` trotz Token → im zweiten Schritt den falschen Header benutzt (`...-ttl-seconds` statt `X-aws-ec2-metadata-token`) oder Token abgelaufen.
- `403` → Token-Pfad mit Version statt `latest`, oder Metadatendienst an der Instanz ausgeschaltet (`HttpEndpoint` = `disabled`).
- Instance-ID richtig abgefragt, Webseite zeigt sie trotzdem nicht → Wert nur ins Log statt nach `/var/www/html/index.html` geschrieben. Apache ohne Startseite antwortet 403.
- Variable bleibt leer, obwohl es von Hand geht → im Skript `$TOKEN` in einfachen Anführungszeichen (`'...'`) geschrieben, dort wird nicht ersetzt. Doppelte Anführungszeichen benutzen.

## Passende Policys
- [../../Policy/ec2/ec2-nur-lesen.md](../../Policy/ec2/ec2-nur-lesen.md)
