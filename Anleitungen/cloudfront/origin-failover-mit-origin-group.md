[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Origin Failover mit einer Origin Group

**Dienst:** CloudFront · **Stichwörter:** cloudfront, origin group, origin failover, zweiter bucket, ausfallsicherheit, primary, secondary, statuscodes, 500, 502, 503, 504, hochverfügbar, zweite region

## Ziel
Fällt der erste Bucket aus, holt CloudFront die Datei aus einem zweiten in einer anderen Region.

## Voraussetzungen
[Distribution mit privatem Bucket](distribution-vor-privatem-s3-mit-oac.md) `firma-reports`. Beide Buckets brauchen dieselben Dateien, automatisch mit [Replikation](../s3/replikation.md).

## Schritte in der Konsole
1. S3 → zweiten Bucket `firma-reports-zweit-111122223333` in `eu-west-1` anlegen, privat. Gleiche Dateien hochladen.
2. CloudFront → Distribution → **Origins** → **Create origin** → zweiter Bucket.
3. **Origin access control settings** → vorhandene OAC → **Create origin**.
4. Angezeigte Policy kopieren → zweiter Bucket → **Permissions** → **Bucket policy** → **Edit** → einfügen → **Save changes**.
5. **Origins** → **Create origin group** (Paar aus Haupt- und Ersatzquelle) → beide hinzufügen, `firma-reports` zuoberst.
6. Name `firma-gruppe`, Codes `403`, `404`, `500`, `502`, `503`, `504` → **Create origin group**.
7. **Behaviors** → Default (`*`) → **Edit** → Origin: `firma-gruppe`, Methods **GET, HEAD** → **Save changes**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| zwei Load Balancer | beide als Origin, ohne Schritte 1, 3 und 4 |
| schneller wechseln | beim Origin **Connection attempts** und **Connection timeout** senken |
| ohne CloudFront | [Failover in Route 53](../route53/health-check-und-failover-routing.md) |

## Prüfen
Datei `test.txt` **nur** in den zweiten Bucket legen. `https://dxxxx.cloudfront.net/test.txt` zeigt sie.

## Typische Fehler
- Kein Wechsel → Code `403` fehlt, oder das Behavior zeigt nicht auf die Gruppe.
- 403 auch vom zweiten → Schritt 4 fehlt.
- Formulare wechseln nicht → geht nur bei GET, HEAD, OPTIONS.

## Aufräumen
Behavior zurück auf den ersten Origin, dann Gruppe, zweiten Origin und zweiten Bucket löschen.

## Mehr dazu
[CloudFront einfach erklärt](einfach-erklaert.md) · [AWS: Origin Failover](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/high_availability_origin_failover.html)
