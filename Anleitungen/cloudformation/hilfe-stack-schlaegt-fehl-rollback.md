[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Hilfe: Stack schlägt fehl (Rollback)

## Ziel
Rollback heisst: Etwas ging schief, und CloudFormation macht alles rückgängig. Du findest den Grund.

## Zuerst: den echten Fehler finden
1. CloudFormation → deinen Stack öffnen → **Events**.
2. Nach unten zum **ältesten** roten Eintrag gehen. Das ist der echte Fehler.
3. `Resource creation cancelled` überspringen, das ist nur eine Folge davon.
4. Steht dort `Embedded stack`? Dann den Unter-Stack öffnen und dort gleich suchen.

## Fall 1: Den Namen gibt es schon
```
already exists
```
**Das heisst:** Du willst etwas anlegen, das schon da ist.

**Das machst du:** In der Vorlage einen anderen Namen nehmen.

## Fall 2: Ein Recht fehlt
```
not authorized
AccessDenied
```
**Das heisst:** Du oder die Rolle des Stacks darf das nicht.

**Das machst du:** Das genannte [Recht](../../Policy/INDEX.md) ergänzen.

## Fall 3: Das Häkchen fehlt
```
InsufficientCapabilities
```
**Das heisst:** Die Vorlage legt Rollen oder Rechte an. Das musst du bestätigen.

**Das machst du:** Beim Erstellen ganz unten das Häkchen bei **I acknowledge …** setzen.

## Fall 4: Etwas wird nicht gefunden
```
does not exist
```
**Das heisst:** Eine ID ist falsch, die Region stimmt nicht, oder das andere Teil ist noch nicht fertig.

**Das machst du:** ID und Region prüfen. Stimmt beides, mit `DependsOn` die Reihenfolge festlegen.

## Fall 5: Der Server meldet sich nicht
```
resource signal
```
**Das heisst:** CloudFormation wartet auf ein «Fertig» vom Server, und es kommt nicht.

**Das machst du:** [Startskript prüfen](stack-wartet-bis-der-server-laeuft-cfn-init.md).

## Und jetzt? Schau auf den Status
| Beim Stack steht | Das machst du |
|---|---|
| `ROLLBACK_COMPLETE` | Stack löschen und neu erstellen |
| `UPDATE_ROLLBACK_COMPLETE` | Vorlage korrigieren, dann **Update** |
| `UPDATE_ROLLBACK_FAILED` | Grund beheben, dann **Stack actions** → **Continue update rollback** |
| `DELETE_FAILED` | [Stack löschen, auch wenn er hängt](stack-loeschen-auch-wenn-er-haengt.md) |

## Prüfen
Der Stack steht auf `CREATE_COMPLETE` oder `UPDATE_COMPLETE`.

## Typische Fehler
- `limit` oder `quota` in der Meldung → Du hast zu viel davon. Altes löschen.
- Grund nicht zu finden → Beim Erstellen unter **Stack failure options** **Preserve successfully provisioned resources** wählen. Dann bleibt alles zum Nachsehen stehen.

## Aufräumen
Stehen gebliebene Teile löschen, sie kosten weiter.

## Mehr dazu
[CloudFormation einfach erklärt](einfach-erklaert.md) · AWS: [Fehler](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/troubleshooting.html), [Rollback fortsetzen](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-continueupdaterollback.html)

---

**Dienst:** CloudFormation · **Stichwörter:** ROLLBACK_COMPLETE, ROLLBACK_IN_PROGRESS, UPDATE_ROLLBACK_FAILED, CREATE_FAILED, DELETE_FAILED, Resource creation cancelled, continue-update-rollback, disable-rollback, stack failure options, InsufficientCapabilities, Fehlersuche
