[Startseite](../../README.md) · [CloudFormation](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Drift eines Stacks erkennen

**Dienst:** CloudFormation · **Stichwörter:** drift, drift detection, detect-stack-drift, drifted, in_sync, modified, deleted, view drift results, describe-stack-resource-drifts, von hand geändert, abweichung, stack actions

## Ziel

Herausfinden, ob Ressourcen eines Stacks ausserhalb von CloudFormation geändert wurden (z. B. von Hand in der Konsole), und sehen, welche Eigenschaft abweicht.

## Voraussetzungen

Ein Stack existiert, z. B. `firma-reports-stack` aus [stack-aus-vorlage-erstellen.md](stack-aus-vorlage-erstellen.md). Zum Üben eine Abweichung erzeugen, z. B. in S3 beim Bucket `firma-reports` von Hand Versioning auf Suspended stellen.

Laut CLI-Hilfe prüft Drift Detection nur Eigenschaften, die in der Vorlage ausdrücklich stehen, und nur Ressourcentypen, die Drift Detection unterstützen. Verschachtelte Stacks (Nested Stacks) werden nicht mitgeprüft.

## Schritte in der Konsole

1. CloudFormation → **Stacks** → Stack auswählen.
2. **Stack actions** → **Detect drift**. Oben erscheint ein Hinweis, dass die Prüfung läuft.
3. Warten. Im Abschnitt **Overview** des Stacks stehen danach **Drift status** und **Last drift check time**.
4. **Stack actions** → **View drift results**.
5. Unter **Resource drift status** steht jede Ressource mit ihrem Status. Bei **MODIFIED** die Ressource wählen, **View drift details**: Spalten **Expected** und **Current**, Unterschiede unter **Differences**.

## Schritte mit der CLI

```bash
STACK=firma-reports-stack

# 1. Pruefung starten, ID merken
DRIFT_ID=$(aws cloudformation detect-stack-drift --stack-name "$STACK" \
  --query StackDriftDetectionId --output text)

# 2. Status abfragen, bis DetectionStatus DETECTION_COMPLETE ist
aws cloudformation describe-stack-drift-detection-status \
  --stack-drift-detection-id "$DRIFT_ID" \
  --query '[DetectionStatus,StackDriftStatus,DriftedStackResourceCount]'

# 3. Abweichende Ressourcen mit Details
aws cloudformation describe-stack-resource-drifts \
  --stack-name "$STACK" \
  --stack-resource-drift-status-filters MODIFIED DELETED \
  --query 'StackResourceDrifts[].[LogicalResourceId,StackResourceDriftStatus,PropertyDifferences]'

# Nur eine einzelne Ressource pruefen
aws cloudformation detect-stack-resource-drift --stack-name "$STACK" --logical-resource-id ReportBucket
```

## Prüfen, ob es geht

Erwartet nach der Übungsänderung:

```
"DETECTION_COMPLETE", "DRIFTED", 1
```

und in den Details der Bucket mit `MODIFIED`. Unter `PropertyDifferences` stehen Pfad der Eigenschaft, `ExpectedValue` (Vorlage) und `ActualValue` (Ist-Zustand).

Ohne Änderung: `StackDriftStatus` ist `IN_SYNC`.

Drift-Status einer Ressource laut CLI-Hilfe: `IN_SYNC`, `MODIFIED`, `DELETED`, `NOT_CHECKED`, `UNKNOWN`. Status der Prüfung selbst: `DETECTION_IN_PROGRESS`, `DETECTION_COMPLETE`, `DETECTION_FAILED`.

## Typische Fehler

- Alte Ergebnisse gelesen → laut AWS vorher prüfen, dass **Last drift check time** neuer ist als die eigene Änderung → Drift Detection neu starten.
- `describe-stack-resource-drifts` zeigt nichts → Prüfung läuft noch → `DetectionStatus` abwarten (`DETECTION_IN_PROGRESS`).
- Änderung wird nicht als Drift erkannt → die geänderte Eigenschaft steht nicht in der Vorlage oder der Ressourcentyp wird nicht geprüft.
- Nur eine Drift-Prüfung pro Stack gleichzeitig → laut AWS warten, bis die laufende fertig ist.
- Drift beheben: Drift Detection ändert nichts. Entweder die Ressource von Hand auf den Vorlagenwert zurückstellen oder die Vorlage an den neuen Stand anpassen und per Change Set aktualisieren ([stack-mit-change-set-aktualisieren.md](stack-mit-change-set-aktualisieren.md)).

## Aufräumen

Nichts zu löschen. Die Übungsänderung zurückstellen (Versioning wieder Enabled) und Drift Detection nochmals laufen lassen, bis `IN_SYNC`.
