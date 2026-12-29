[Startseite](../../README.md) · [CodePipeline](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Pipeline starten und Fehler finden

## Ziel
Eine Pipeline (Fliessband für neuen Code) von Hand starten und bei Rot schnell die Ursache finden.

## Voraussetzungen
Eine [Pipeline](code-automatisch-bauen-und-veroeffentlichen-pipeline.md).

## Schritte in der Konsole
1. CodePipeline → `webshop-pipeline` öffnen.
2. **Release change** startet sie mit der neuesten Quelle.
3. Rot? Von links nach rechts schauen. Die **erste** rote Stufe zählt.
4. Details der roten Stufe öffnen und die Meldung lesen.
5. Fehler beheben.
6. An der roten Stufe **Retry** wählen, oder ganz neu mit **Release change**.

## Der Reihe nach prüfen
| Rot ist | Nachsehen | Häufig |
|---|---|---|
| Source | Bucket und Rolle | Versioning aus, Dateiname falsch, Leserecht fehlt |
| Build | Link zu CodeBuild, Build-Log | ECR-Rechte fehlen, **Privileged** aus, YAML-Fehler, buildspec im Unterordner |
| Deploy | ECS → Service → Events | `imagedefinitions.json` fehlt, falscher Containername, `iam:PassRole` fehlt |

Stoppen neue Container sofort: [Tasks stoppen](../ecs/hilfe-container-stoppt-sofort-wieder.md).

## Prüfen
Alle Stufen zeigen **Succeeded**.

## Typische Fehler
- Änderung an der buildspec wirkt nicht → neue `source.zip` hochladen.
- **Retry** geht nicht → nur möglich, wenn in der Stufe etwas fehlgeschlagen ist. Sonst **Release change**.

## Aufräumen
Nichts Eigenes. Pipeline löschen: [siehe dort](code-automatisch-bauen-und-veroeffentlichen-pipeline.md#aufräumen).

## Mehr dazu
[Policy: Logs lesen](../../Policy/cloudwatch/darf-logs-lesen.md) · [Policy: Build starten](../../Policy/codebuild/pipeline-darf-codebuild-starten.md)

---

**Dienst:** CodePipeline · **Stichwörter:** codepipeline, release change, start-pipeline-execution, pipeline fehlgeschlagen, failed, get-pipeline-state, errordetails, stage wiederholen, retry, build log, fehlersuche, troubleshooting, Hand
