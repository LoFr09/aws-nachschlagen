[Startseite](../../README.md) · [CodePipeline](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Pipeline von Hand starten, Fehler finden, Stage wiederholen

**Dienst:** CodePipeline · **Stichwörter:** codepipeline, release change, start-pipeline-execution, pipeline fehlgeschlagen, failed, get-pipeline-state, errordetails, stage wiederholen, retry, build log, fehlersuche, troubleshooting

## Ziel

Eine Pipeline gezielt starten und bei einem Fehler in wenigen Schritten zur Ursache kommen.

## Voraussetzungen

- Pipeline `webshop-pipeline`, siehe [pipeline-s3-build-ecs-deploy.md](pipeline-s3-build-ecs-deploy.md).

## Schritte in der Konsole

1. CodePipeline, `webshop-pipeline` öffnen.
2. Starten: **Release change**. Die Pipeline holt die neueste Version der Quelle.
3. Fehler finden: Die rote Stage zeigt die fehlgeschlagene Action. Über die Details der Action kommst du zur Meldung.
4. Bei der Build-Action führt der Link zu CodeBuild. Dort das Build-Log lesen, die fehlgeschlagene Phase steht oben.
5. Bei der Deploy-Action zu ECS wechseln: Service `webshop-api`, Reiter Events und Deployments ansehen.
6. Nach der Behebung: an der fehlgeschlagenen Stage die Wiederholung starten (Retry, wahlweise nur die fehlgeschlagenen Actions) oder die ganze Pipeline mit **Release change** neu starten.

## Schritte mit der CLI

```bash
export AWS_REGION=eu-central-1

# 1. Starten und Ausführungs-ID merken
EXEC_ID=$(aws codepipeline start-pipeline-execution --name webshop-pipeline \
  --query pipelineExecutionId --output text)

# 2. Stand je Stage und Action, mit Fehlermeldung
aws codepipeline get-pipeline-state --name webshop-pipeline \
  --query 'stageStates[].actionStates[].{Action:actionName,Status:latestExecution.status,Fehler:latestExecution.errorDetails.message,Link:latestExecution.externalExecutionUrl}'

# 3. Bei Build-Fehler: letzten Build des Projekts ansehen (Liste ist absteigend sortiert, [0] = neuester)
BUILD_ID=$(aws codebuild list-builds-for-project --project-name webshop-pipeline-build \
  --query 'ids[0]' --output text)
aws codebuild batch-get-builds --ids $BUILD_ID \
  --query 'builds[0].{Status:buildStatus,Phasen:phases[?phaseStatus==`FAILED`].[phaseType,contexts[0].message]}'

# 4. Nach der Behebung nur die fehlgeschlagenen Actions der Stage wiederholen
aws codepipeline retry-stage-execution --pipeline-name webshop-pipeline \
  --stage-name Build --pipeline-execution-id $EXEC_ID --retry-mode FAILED_ACTIONS
```

## Prüfen, ob es geht

```bash
aws codepipeline list-pipeline-executions --pipeline-name webshop-pipeline \
  --query 'pipelineExecutionSummaries[0].{Status:status,ID:pipelineExecutionId}'
```

Erwartet: `Status` = `Succeeded`.

## Typische Fehler

- Wo steckt der Fehler? Immer von links nach rechts: Source, dann Build, dann Deploy. Die erste rote Action zählt.
- Source rot → Bucket, Key oder Versioning falsch, oder Pipeline-Rolle darf das Objekt nicht lesen.
- Build rot → CodeBuild-Log lesen, nicht raten. Häufig: ECR-Rechte fehlen, Privileged mode aus, buildspec nicht im Wurzelordner, YAML-Fehler.
- Deploy rot → ECS-Service-Events lesen. Häufig: `imagedefinitions.json` fehlt oder falscher Container-Name, PassRole fehlt, neue Tasks stoppen sofort (dann [../ecs/fehlersuche-tasks-stoppen-sofort.md](../ecs/fehlersuche-tasks-stoppen-sofort.md)).
- `retry-stage-execution` scheitert → eine Stage lässt sich nur wiederholen, wenn darin Actions fehlgeschlagen sind; mit `ALL_ACTIONS` darf keine Action mehr laufen → Status prüfen, sonst neu starten.
- Nach einer Änderung an der buildspec läuft der alte Stand → buildspec liegt in der Quelle → neue `source.zip` hochladen, nicht nur das Projekt ändern.

## Aufräumen

Nichts Eigenes. Pipeline löschen siehe [pipeline-s3-build-ecs-deploy.md](pipeline-s3-build-ecs-deploy.md).

## Passende Policys

- [CodePipeline startet CodeBuild](../../Policy/codebuild/codepipeline-build-starten.md)
- [Logs lesen](../../Policy/cloudwatch/logs-lesen.md)
