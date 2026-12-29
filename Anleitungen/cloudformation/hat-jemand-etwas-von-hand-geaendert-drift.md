[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Hat jemand etwas von Hand geändert? (Drift)

## Ziel
Drift heisst: Jemand hat etwas von Hand geändert, und die Vorlage stimmt nicht mehr. CloudFormation zeigt dir die Unterschiede.

## Voraussetzungen
Ein Stack, z. B. `firma-reports-stack`: [Stack erstellen](vorlage-hochladen-und-stack-erstellen.md). Zum Üben in S3 beim Bucket das Versioning ausschalten (**Suspend**).

## Schritte in der Konsole
1. CloudFormation → **Stacks** → Stack wählen.
2. **Stack actions** → **Detect drift**.
3. Kurz warten.
4. **Stack actions** → **View drift results**.
5. Ressource mit **MODIFIED** wählen → **View drift details**.
6. **Expected** ist die Vorlage, **Current** ist die Wirklichkeit.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Tun |
|---|---|
| Änderung rückgängig machen | im Dienst von Hand zurückstellen |
| Änderung behalten | Vorlage anpassen, dann [Change Set](aenderung-zuerst-ansehen-dann-ausfuehren-change-set.md) |
| Wer hat es geändert? | [CloudTrail Event History](../cloudtrail/nachsehen-wer-was-gemacht-hat-event-history.md) |

## Prüfen
Nach der Korrektur nochmals **Detect drift**: **Drift status** ist **IN_SYNC**.

## Typische Fehler
- Altes Ergebnis → bei **Last drift check time** die Zeit ansehen und neu prüfen.
- Änderung wird nicht gefunden → es zählt nur, was in der Vorlage steht.
- **NOT_CHECKED** → dieser Ressourcentyp wird nicht geprüft.
- Unter-Stacks fehlen → jeden einzeln prüfen.

## Aufräumen
Nichts zu löschen. Übungsänderung zurückstellen.

## Mehr dazu
[CloudFormation einfach erklärt](einfach-erklaert.md) · [Stack löschen](stack-loeschen-auch-wenn-er-haengt.md) · [AWS: Drift](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-stack-drift.html)

---

**Dienst:** CloudFormation · **Stichwörter:** drift, drift detection, detect-stack-drift, drifted, in_sync, modified, deleted, view drift results, describe-stack-resource-drifts, von hand geändert, abweichung, stack actions, Stacks
