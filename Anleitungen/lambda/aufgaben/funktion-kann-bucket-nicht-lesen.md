[Startseite](../../../README.md) · [Lambda](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung-der-reihe-nach-prüfen) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht)

# Defekte Lambda-Funktion: S3-Dateien werden nicht aufgelistet

**Dienst:** Lambda · **Stichwörter:** troubleshooting, fehlersuche, lambda, s3, listbucket, getobject, accessdenied, umgebungsvariable, bucket_name, timeout, handler, logs, statuscode 500

## Aufgabe

Eine vorhandene Funktion soll die Dateien eines Buckets auflisten, liefert aber einen Fehler. Finde und behebe die Ursachen.

## Lösung: der Reihe nach prüfen

1. **Testen** und die Antwort genau lesen. Achtung: Die Funktion kann «erfolgreich» sein und im Text trotzdem `statusCode: 500` haben, wenn der Code Fehler selbst abfängt. **Den Inhalt lesen, nicht nur das grüne Feld.**
2. Meldung einordnen:

| Meldung | Ursache |
|---|---|
| `AccessDenied` bei ListObjectsV2 | Rolle ohne `s3:ListBucket` |
| `AccessDenied` bei GetObject | Rolle ohne `s3:GetObject` |
| `NoSuchBucket` | Bucket-Name falsch oder Umgebungsvariable fehlt |
| `Unable to import module` oder `Handler … missing` | Handler passt nicht zu Datei und Funktion |
| `Task timed out` | Timeout zu kurz, oder Funktion in einer VPC ohne Weg zu S3 |
| `SyntaxError` | Code, Zeile steht dabei |

3. **Konfiguration > Umgebungsvariablen:** Name im Code (`os.environ[...]`) und in der Konsole genau vergleichen, auch Gross- und Kleinschreibung.
4. **Konfiguration > Berechtigungen:** Rolle öffnen. Es braucht zwei verschiedene Ressourcen:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:ListBucket", "Resource": "arn:aws:s3:::BUCKET" },
    { "Effect": "Allow", "Action": "s3:GetObject", "Resource": "arn:aws:s3:::BUCKET/*" }
  ]
}
```

   *Warum zwei:* Auflisten geht auf den Bucket, Lesen auf die Objekte darin.
5. Code geändert? **Deploy** drücken, dann neu testen.
6. Weitersuchen. Oft ist mehr als ein Fehler eingebaut.

## Prüfen

Antwort `statusCode: 200` mit den Dateinamen. In CloudWatch Logs kein Fehler mehr.

```bash
aws lambda invoke --function-name FUNKTION antwort.json && cat antwort.json
aws logs tail /aws/lambda/FUNKTION --since 10m
```

## Wenn es nicht geht

- Keine Logs → der Rolle fehlen die Log-Rechte (`AWSLambdaBasicExecutionRole`).
- Leere Liste, kein Fehler → Bucket ist leer oder das Präfix stimmt nicht.

Passt zur offiziellen Beispielaufgabe: <https://skills53.ch/regionals/training/example-tasks/lambda-troubleshooting/>
