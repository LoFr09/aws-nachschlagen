[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Stack löschen, auch wenn es hängt (DELETE_FAILED)

**Dienst:** CloudFormation · **Stichwörter:** delete-stack, stack löschen, delete_failed, retain resources, force delete, deletionpolicy, retain, termination protection, bucket nicht leer, aufräumen, teardown, delete_complete

## Ziel
Einen Stack (alles, was eine Vorlage gebaut hat) löschen, auch wenn es hängt.

## Voraussetzungen
Daten sichern. Alles im Stack wird gelöscht, ausser Ressourcen mit `DeletionPolicy: Retain`.

## Schritte in der Konsole
1. S3 → jeden Bucket aus dem Stack wählen → **Empty**. Das löscht auch alte Versionen.
2. CloudFormation → **Stacks** → Stack wählen.
3. **Delete** → **Delete**. Warten, bis der Stack aus der Liste verschwindet.

Steht dort `DELETE_FAILED`:
1. Reiter **Events** → Grund lesen und beheben.
2. **Retry delete**.
3. **Delete this stack but retain resources**: Ressource wählen, die stehen bleiben darf. Oder **Force delete this entire stack**: Alles, was klemmt, bleibt stehen.
4. **Delete**. Die übrigen Ressourcen danach selbst löschen.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Löschschutz ist an | **Stack actions** → **Edit termination protection** → **Disable** → **Save** |
| Mehrere Stacks | zuerst die App, dann das Netz |
| Bucket soll bleiben | vorher [DeletionPolicy](deletion-policy-daten-behalten.md) setzen |

## Prüfen
Statusfilter auf **Deleted** stellen: Der Stack steht dort mit `DELETE_COMPLETE`.

## Typische Fehler
- Bucket nicht leer → **Empty**, nochmals löschen.
- Security Group klemmt → sie hängt noch an etwas ausserhalb des Stacks. Das zuerst lösen.
- Export in Gebrauch → links **Exports** → Namen anklicken. Den Stack dort zuerst löschen.
- Rechte fehlen → du brauchst auch die Rechte für S3, EC2 usw.

## Aufräumen
Ressourcen mit `Retain` oder `DELETE_SKIPPED` von Hand löschen. Sie kosten weiter.

## Mehr dazu
[CloudFormation einfach erklärt](einfach-erklaert.md) · [Policy: Löschen verbieten](../../Policy/s3/s3-loeschen-verbieten.md) · [AWS: Stack löschen](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-delete-stack.html)
