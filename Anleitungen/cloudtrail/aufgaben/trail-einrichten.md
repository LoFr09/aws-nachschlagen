[Startseite](../../../README.md) · [CloudTrail](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Alle Änderungen im Konto dauerhaft aufzeichnen (Trail)

**Dienst:** CloudTrail · **Stichwörter:** cloudtrail, trail, audit, protokoll, s3, multi-region, alle regionen, log file validation, protokolldateiprüfung, management events, verwaltungsereignisse

## Aufgabe

Die Sicherheit verlangt, dass alle Verwaltungsaktionen in allen Regionen länger als 90 Tage aufbewahrt werden. Man muss merken können, wenn jemand die Protokolle verändert.

## Lösung

<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

1. **CloudTrail > Trails > Trail erstellen**, Name `konto-audit`. Ein Trail zeichnet dauerhaft auf, in der Konsole immer für alle Regionen.
2. **Neuen S3-Bucket erstellen lassen.** Die Konsole setzt die Erlaubnis dann selbst.
3. SSE-KMS (eigener Schlüssel) ausschalten, wenn nicht verlangt. Er kostet.
4. **Protokolldateiprüfung einschalten.** Sie zeigt, ob eine Datei verändert oder gelöscht wurde.
5. **Verwaltungsereignisse**, Lesen und Schreiben. Datenereignisse nur, wenn verlangt, sie kosten extra.
6. Erstellen.

Genauer: [Trail für alle Regionen](../trail-fuer-alle-regionen.md)

</details>

## Prüfen

In der Liste der Trails steht der Status auf «Protokollierung». Nach einigen Minuten liegen im Bucket Dateien unter `AWSLogs/KONTO-ID/CloudTrail/`.

## Wenn es nicht geht

- `InsufficientS3BucketPolicyException` → vorhandener Bucket ohne Erlaubnis: [Bucket Policy](../bucket-policy-fuer-trail.md).
- Keine Dateien → Trail öffnen und die Protokollierung starten.

## Aufräumen

Trail löschen, dann den Bucket leeren und löschen.
