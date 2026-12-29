[Startseite](../../README.md) · [CloudWatch](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Webseite automatisch testen (Synthetics Canary)

**Dienst:** CloudWatch Synthetics, IAM, S3 · **Stichwörter:** canary, synthetics, webseite überwachen, heartbeat, uptime, SuccessPercent, selenium, create-canary, start-canary, erreichbarkeit

## Ziel
Ein Canary ist ein Roboter, der alle 5 Minuten deine Webseite öffnet. Klappt es nicht, kommt ein Alarm.

## Voraussetzungen
- Webseite, die von aussen erreichbar ist.
- [SNS-Topic mit E-Mail-Abo](../sns/topic-mit-email-abo.md) `app-alarm` (verschickt die Mail).
- Jeder Lauf kostet.

## Schritte in der Konsole
1. CloudWatch → **Application Signals** → **Synthetics Canaries** → **Create Canary**.
2. **Use a blueprint** → **Heartbeat monitoring**.
3. **Name:** `webseite-ok`.
4. **Application or endpoint URL:** `https://www.example.com`.
5. **Schedule:** alle 5 Minuten.
6. **Access permissions:** neue Rolle erstellen lassen.
7. **Alarms:** einen Alarm hinzufügen, Topic `app-alarm` wählen.
8. **Create canary**.
9. Steht er auf **Ready**: **Actions** → **Start**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Schnittstelle (API) prüfen | Blueprint **API canary** |
| Tote Links finden | Blueprint **Broken link checker** |
| Interne Seite in der VPC | **VPC settings**: VPC, Subnetze, Security Group |
| Nur einmal prüfen | **Schedule**: einmal |

## Prüfen
Nach dem ersten Lauf steht der Canary auf **Passed**. Öffne ihn: Du siehst ein Bild der Seite.

## Typische Fehler
- **Failed**, obwohl die Seite geht → Lauf öffnen, Bild und Logs ansehen, Adresse prüfen.
- Canary auf **Error** → Meldung oben im Canary lesen, meist fehlt der Rolle ein Recht.
- Interne Seite nicht erreichbar → **VPC settings** fehlen.

## Aufräumen
1. **Actions** → **Stop**, dann **Actions** → **Delete**. Rolle mitlöschen lassen.
2. Alarm `Synthetics-Alarm-webseite-ok…`, Log Group `/aws/lambda/cwsyn-webseite-ok…` und Bucket mit den Ergebnissen löschen.

## Mehr dazu
[CloudWatch einfach erklärt](einfach-erklaert.md) · AWS: [Canary anlegen](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries_Create.html), [Canary löschen](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/synthetics_canaries_deletion.html)
