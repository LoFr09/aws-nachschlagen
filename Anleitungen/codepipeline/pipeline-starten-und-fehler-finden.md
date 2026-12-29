[Startseite](../../README.md) · [CodePipeline](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Pipeline von Hand starten, Fehler finden, Stage wiederholen

**Dienst:** CodePipeline · **Stichwörter:** codepipeline, release change, start-pipeline-execution, pipeline fehlgeschlagen, failed, get-pipeline-state, errordetails, stage wiederholen, retry, build log, fehlersuche, troubleshooting

## Ziel
Eine Pipeline (Fliessband für neuen Code) von Hand starten und bei Rot schnell die Ursache finden.

## Voraussetzungen
Eine [Pipeline](pipeline-s3-build-ecs-deploy.md).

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

Stoppen neue Container sofort: [Tasks stoppen](../ecs/fehlersuche-tasks-stoppen-sofort.md).

## Prüfen
Alle Stufen zeigen **Succeeded**.

## Typische Fehler
- Änderung an der buildspec wirkt nicht → neue `source.zip` hochladen.
- **Retry** geht nicht → nur möglich, wenn in der Stufe etwas fehlgeschlagen ist. Sonst **Release change**.

## Aufräumen
Nichts Eigenes. Pipeline löschen: [siehe dort](pipeline-s3-build-ecs-deploy.md#aufräumen).

## Mehr dazu
[Policy: Logs lesen](../../Policy/cloudwatch/logs-lesen.md) · [Policy: Build starten](../../Policy/codebuild/codepipeline-build-starten.md)
