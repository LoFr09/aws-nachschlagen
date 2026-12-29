[Startseite](../../../README.md) · [Lambda](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Defekte Lambda-Funktion: S3-Dateien werden nicht aufgelistet

**Dienst:** Lambda · **Stichwörter:** troubleshooting, fehlersuche, lambda, s3, listbucket, getobject, accessdenied, umgebungsvariable, bucket_name, timeout, handler, logs, statuscode 500

## Aufgabe

Eine vorhandene Funktion soll die Dateien eines Buckets (Dateiablage) auflisten. Sie liefert aber einen Fehler. Finde und behebe die Ursachen.

## Lösung

<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

1. Tab **Test** → **Test**. Den Text lesen, nicht nur das grüne Feld. Dort kann trotzdem `statusCode: 500` stehen.
2. Meldung in der Tabelle suchen:

| Meldung | Beheben |
|---|---|
| `AccessDenied` bei ListObjectsV2 | Rolle braucht `s3:ListBucket` |
| `AccessDenied` bei GetObject | Rolle braucht `s3:GetObject` |
| `NoSuchBucket` | Bucket-Name oder Umgebungsvariable falsch |
| `Unable to import module`, `Handler … missing` | Handler (Startpunkt im Code) korrigieren |
| `Task timed out` | Timeout erhöhen, oder in der VPC fehlt der Weg zu S3 |
| `SyntaxError` | Zeile steht dabei |

3. **Konfiguration > Umgebungsvariablen:** Name genau mit `os.environ[...]` im Code vergleichen. Gross und klein zählt.
4. **Konfiguration > Berechtigungen:** Rolle öffnen. Auflisten geht auf den Bucket, Lesen auf die Dateien darin (`/*`):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:ListBucket", "Resource": "arn:aws:s3:::BUCKET" },
    { "Effect": "Allow", "Action": "s3:GetObject", "Resource": "arn:aws:s3:::BUCKET/*" }
  ]
}
```

5. Code geändert? **Deploy** drücken.
6. Nochmals testen und weitersuchen. Oft ist mehr als ein Fehler eingebaut.

</details>

## Prüfen

**Test** zeigt `statusCode: 200` und die Dateinamen.

## Wenn es nicht geht

- Keine Logs → der Rolle fehlt `AWSLambdaBasicExecutionRole`.
- Leere Liste ohne Fehler → Bucket ist leer oder das Präfix (Anfang des Dateinamens) stimmt nicht.
- Mehr Hilfe: [Testen und Logs](../test-event-und-logs-pruefen.md)

## Aufräumen

Nichts, du hast nur Bestehendes repariert.

Passt zur offiziellen Beispielaufgabe: <https://skills53.ch/regionals/training/example-tasks/lambda-troubleshooting/>
