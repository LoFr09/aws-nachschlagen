[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Images automatisch in eine andere Region kopieren

**Dienst:** ECR · **Stichwörter:** ecr, replication, replikation, cross-region, cross-account, andere region, disaster recovery, put-replication-configuration, repositoryFilters, PREFIX_MATCH

## Ziel
Jedes neue Image (Programm-Paket) in `webshop` erscheint automatisch auch in der Region `eu-west-1`.

## Voraussetzungen
[Repository `webshop`](repository-anlegen-image-pushen.md) in `eu-central-1`. Kopiert wird nur, was **nach** dem Einschalten gepusht wird.

## Schritte in der Konsole
1. ECR in `eu-central-1` → **Private registry** → **Settings**.
2. Bei **Replication configuration** → **Edit** → **Add replication rule**.
3. Cross-Region replication einschalten → **Next**.
4. Zielregion `eu-west-1` → **Next**.
5. Filter `webshop` → **Add** → **Next**. Er trifft alle Namen, die so beginnen.
6. **Submit rule**.
7. Ein neues Image pushen. Das Repository im Ziel legt ECR selbst an.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Alle Repositories | Filter weglassen |
| In ein anderes Konto | Cross-account replication einschalten, dazu Erlaubnis unten |
| Löschen auch im Ziel | **Delete replication** einschalten |
| Im Ziel feste Tags oder Lifecycle | [Creation Template](repository-creation-template.md) in der Zielregion, für `REPLICATION` |

Erlaubnis im **Zielkonto**, in der Zielregion: ECR → **Private registry** → **Features & Settings** → **Permissions** → **Generate statement** → **Replication - cross account** → Kontonummer der Quelle → **Save**.

## Prüfen
Region auf `eu-west-1` umstellen → ECR → `webshop`: Das neue Tag ist da. Sonst kurz warten.

## Typische Fehler
- Altes Image fehlt → neu pushen.
- Gar nichts kommt an → Filter prüfen.
- Anderes Konto bekommt nichts → Erlaubnis im Zielkonto fehlt.

## Aufräumen
Regel löschen, dann das Repository in `eu-west-1`. Beide Kopien kosten Speicher.

## Mehr dazu
[ECR einfach erklärt](einfach-erklaert.md) · [AWS: Replikation](https://docs.aws.amazon.com/AmazonECR/latest/userguide/replication.html) · [AWS: Einrichten](https://docs.aws.amazon.com/AmazonECR/latest/userguide/registry-settings-configure.html)
