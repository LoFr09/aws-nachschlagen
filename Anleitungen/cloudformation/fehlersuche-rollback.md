[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlersuche: Stack macht Rollback

**Dienst:** CloudFormation · **Stichwörter:** ROLLBACK_COMPLETE, ROLLBACK_IN_PROGRESS, UPDATE_ROLLBACK_FAILED, CREATE_FAILED, DELETE_FAILED, Resource creation cancelled, continue-update-rollback, disable-rollback, stack failure options, InsufficientCapabilities

## Ziel
Rollback heisst: Etwas ging schief und CloudFormation macht alles rückgängig. So findest du den Grund.

## Der Reihe nach prüfen
1. CloudFormation → Stack → **Events**.
2. Zum **ältesten** roten Eintrag scrollen. `Resource creation cancelled` ist nur eine Folge.
3. Steht dort `Embedded stack …`? Dann die **Events** des Unter-Stacks ansehen.
4. Grund beheben:

| Meldung enthält | Beheben |
|---|---|
| `already exists` | anderen Namen nehmen oder Altes löschen |
| `not authorized`, `AccessDenied` | dir oder der Stack-Rolle fehlt das Recht |
| `InsufficientCapabilities` | Häkchen bei **I acknowledge …** setzen |
| `limit`, `quota` | Altes löschen oder kleiner bauen |
| `resource signal` | [User Data prüfen](cfn-init-und-creation-policy.md) |
| `does not exist` | ID, Region oder Reihenfolge (`DependsOn`) |

5. Je nach Status weitermachen:

| Status | Tun |
|---|---|
| `ROLLBACK_COMPLETE` | Stack löschen, neu erstellen |
| `UPDATE_ROLLBACK_COMPLETE` | Vorlage korrigieren, **Update** |
| `UPDATE_ROLLBACK_FAILED` | Grund beheben, **Stack actions** → **Continue update rollback** |
| `DELETE_FAILED` | [Stack löschen](stack-loeschen.md) |

Findest du den Grund nicht: beim Erstellen unter **Stack failure options** **Preserve successfully provisioned resources** wählen. Dann bleibt alles stehen und du kannst nachsehen.

## Prüfen
Der Stack steht auf `CREATE_COMPLETE` oder `UPDATE_COMPLETE`.

## Typische Fehler
- Stack in `ROLLBACK_COMPLETE` aktualisieren → geht nicht, zuerst löschen.
- Bei **Continue update rollback** Ressourcen übersprungen → Vorlage danach anpassen und [Drift prüfen](drift-erkennen.md).

## Aufräumen
Stehen gebliebene Ressourcen löschen, sie kosten weiter.

## Mehr dazu
[CloudFormation einfach erklärt](einfach-erklaert.md) · AWS: [Fehler](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/troubleshooting.html), [Rollback fortsetzen](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-continueupdaterollback.html)
