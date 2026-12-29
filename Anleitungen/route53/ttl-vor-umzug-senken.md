[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# TTL vor einem Umzug senken

**Dienst:** Route 53 · **Stichwörter:** route53, ttl, time to live, umzug, migration, dns cache, neue ip, schnell umschalten, alte ip bleibt, 300, 60, 172800, ns ttl

## Ziel
Die TTL sagt, wie viele Sekunden andere die alte Antwort behalten. Senkst du sie **vor** dem Wechsel, gilt die neue IP nach einer Minute überall.

## Voraussetzungen
Ein bestehender [A-Eintrag](hosted-zone-und-a-record.md). Ein Alias hat keine eigene TTL, dort fällt das Senken weg.

## Schritte in der Konsole
1. Route 53 → Zone `example.com` → `www` markieren → **Edit record**.
2. Alte TTL notieren, z. B. `3600`.
3. TTL auf `60`, IP **nicht** ändern → **Save**.
4. So lange warten, wie die **alte** TTL war, hier 1 Stunde.
5. **Edit record** → neue IP eintragen, TTL `60` lassen → **Save**.
6. Testen. Alten Server noch laufen lassen.
7. Alles gut: TTL wieder auf `3600` → **Save**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| neue Name Server statt neue IP | TTL des **NS**-Eintrags auf 60 bis 900 senken, alt und neu, zwei Tage warten |
| zurück auf den alten Server | alte IP wieder eintragen, 1 Minute warten |

## Prüfen
Auf dem PC nach Schritt 5 und einer Minute: `nslookup www.example.com`. Erwartet: die neue IP.

## Typische Fehler
- Benutzer landen auf dem alten Server → zu kurz gewartet in Schritt 4.
- IP und TTL zusammen geändert → die alte Antwort bleibt bis zum Ende der alten TTL. Zuerst nur die TTL ändern.

## Aufräumen
Alten Server erst abschalten, wenn ihn niemand mehr benutzt. Bis dahin kostet er.

## Mehr dazu
[Route 53 einfach erklärt](einfach-erklaert.md) · [Name Server umstellen](domain-extern-registriert-nameserver-umstellen.md) · [AWS: DNS umziehen](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/migrate-dns-domain-in-use.html)
