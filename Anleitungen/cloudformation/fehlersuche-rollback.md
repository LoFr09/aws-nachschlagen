[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlersuche: Stack macht Rollback

**Dienst:** CloudFormation · **Stichwörter:** ROLLBACK_COMPLETE, ROLLBACK_IN_PROGRESS, UPDATE_ROLLBACK_FAILED, CREATE_FAILED, DELETE_FAILED, Resource creation cancelled, continue-update-rollback, disable-rollback, stack failure options, InsufficientCapabilities

## Ziel
Den echten Grund finden und den Stack wieder brauchbar machen.

## Voraussetzungen
```bash
export AWS_REGION=eu-central-1
STACK=mein-stack
```

## Der Reihe nach prüfen
**1. Status ansehen**
```bash
aws cloudformation describe-stacks --stack-name $STACK \
  --query 'Stacks[0].[StackStatus,StackStatusReason]'
```

**2. Den ersten Fehler finden.** Der **älteste** Fehler zählt. `Resource creation cancelled` ist nur die Folge.
```bash
aws cloudformation describe-events --stack-name $STACK \
  --filters FailedEvents=true \
  --query 'sort_by(OperationEvents,&Timestamp)[].[Timestamp,LogicalResourceId,ResourceStatusReason]' \
  --output table
```
Konsole: Stack → **Events** → zum ältesten roten Eintrag scrollen.

**3. Unter-Stack?** Steht dort `Embedded stack …`, Schritt 2 mit dem Namen des Unter-Stacks wiederholen.

**4. Grund beheben**

| Meldung enthält | Lösung |
|---|---|
| `already exists` | Festen Namen ändern oder alte Ressource löschen |
| `not authorized` / `AccessDenied` | Deinem Benutzer oder der Stack-Rolle fehlt das Recht |
| `InsufficientCapabilities` | `--capabilities CAPABILITY_NAMED_IAM` |
| `limit` / `quota` | Alte Ressourcen löschen, andere Grösse |
| `Failed to receive … resource signal` | [User Data prüfen](cfn-init-und-creation-policy.md) |
| `does not exist` | ID, Region oder Reihenfolge (`DependsOn`) prüfen |

**5. Stack je nach Status retten**

`ROLLBACK_COMPLETE` (erstes Anlegen missglückt): lässt sich nicht aktualisieren. Löschen und neu.
```bash
aws cloudformation delete-stack --stack-name $STACK
aws cloudformation wait stack-delete-complete --stack-name $STACK
```
`UPDATE_ROLLBACK_COMPLETE`: Stack ist wieder auf dem alten Stand. Vorlage korrigieren und nochmals aktualisieren.

`UPDATE_ROLLBACK_FAILED`: Grund beheben, dann weiter.
```bash
aws cloudformation continue-update-rollback --stack-name $STACK
```
Hilft das nicht, die blockierende Ressource überspringen (Name aus Schritt 2):
```bash
RESSOURCE=Server
aws cloudformation continue-update-rollback --stack-name $STACK \
  --resources-to-skip $RESSOURCE
```
`DELETE_FAILED`: meist ein voller Bucket oder etwas, das noch benutzt wird. Leeren und nochmals löschen, oder die Ressource stehen lassen:
```bash
RESSOURCE=Daten
aws cloudformation delete-stack --stack-name $STACK --retain-resources $RESSOURCE
```

**6. Beim nächsten Versuch nichts wegräumen lassen.** So kannst du die fehlerhafte Ressource ansehen:
```bash
aws cloudformation deploy --stack-name $STACK \
  --template-file vorlage.yaml --disable-rollback
```
Konsole: beim Erstellen auf der Seite **Configure stack options** → **Stack failure options** → **Preserve successfully provisioned resources** → **Next** → **Submit**. Danach Vorlage korrigieren und nochmals ausrollen.

## Prüfen, ob es geht
```bash
aws cloudformation describe-stacks --stack-name $STACK --query 'Stacks[0].StackStatus'
```
Erwartet: `CREATE_COMPLETE` oder `UPDATE_COMPLETE`.

## Typische Fehler
- `ROLLBACK_COMPLETE` und `deploy` nochmals gestartet → zuerst löschen.
- Übersprungene Ressource passt nicht mehr zur Vorlage → Vorlage anpassen, danach [Drift prüfen](drift-erkennen.md).
- Vorlage erst beim Ausrollen geprüft → vorher `aws cloudformation validate-template --template-body file://vorlage.yaml`.

## Aufräumen
Mit `--retain-resources` behaltene Ressourcen von Hand löschen, sie kosten weiter.

## Mehr dazu
- AWS: [Fehlerbehebung](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/troubleshooting.html), [Stack failure options](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stack-failure-options.html), [Rollback fortsetzen](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-continueupdaterollback.html)
- [Change Set zuerst ansehen](stack-mit-change-set-aktualisieren.md)
