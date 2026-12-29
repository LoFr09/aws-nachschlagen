[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lifecycle Policy setzen, damit alte Images automatisch gelöscht werden

**Dienst:** ECR · **Stichwörter:** ecr, lifecycle policy, lebenszyklus, alte images löschen, untagged, expire, imagecountmorethan, sinceimagepushed, rulepriority, aufräumen, cleanup

## Ziel
ECR räumt selbst auf. Images (Programm-Pakete) ohne Tag verschwinden nach 14 Tagen. Von `v1`, `v2` und so weiter bleiben höchstens 10.

## Voraussetzungen
[Repository `webshop`](repository-anlegen-image-pushen.md)

## Schritte in der Konsole
1. ECR → **Repositories** → `webshop` auswählen → **Actions** → **Lifecycle policies**.
2. **Create rule**.
3. **Rule priority** `1`, **Image status** **Untagged** (ohne Etikett).
4. **Days since image created** `14`, **Rule action** **Expire** (löschen) → **Save**.
5. Nochmals **Create rule**.
6. **Rule priority** `2`, **Image status** **Tagged (wildcard matching)**, Muster `v*`.
7. **Image count** `10`, **Expire** → **Save**.

Vorher testen: **Edit test rules** → Regel anlegen → **Save and run test**. Es wird nichts gelöscht.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Nur die letzten 5 behalten | **Any**, **Image count** `5` |
| Lange nicht benutzt | **Days since last recorded pull time** |
| Billig aufheben statt löschen | **Archive** |
| `prod` oder `beta` | zwei Regeln, je ein Muster |

## Prüfen
Unter **Lifecycle policies** stehen beide Regeln. Gelöscht wird innerhalb von 24 Stunden.

## Typische Fehler
- Regel mit **Any** abgelehnt → sie braucht die höchste Zahl bei **Rule priority**.
- Priorität schon vergeben → jede Regel braucht eine eigene Zahl.
- Zwei Muster in einer Regel treffen nichts → ein Image müsste beide tragen. Zwei Regeln machen.
- Benutztes Image ist weg → gelöscht bleibt gelöscht. Vorher den Test nutzen.

## Aufräumen
**Lifecycle policies** → Regeln löschen.

## Mehr dazu
[ECR einfach erklärt](einfach-erklaert.md) · [Von Hand löschen](image-loeschen-und-aufraeumen.md) · [Vorlage als JSON](../../Policy/ecr/ecr-lifecycle-policy.md) · [AWS: Lifecycle Policy](https://docs.aws.amazon.com/AmazonECR/latest/userguide/lp_creation.html)
