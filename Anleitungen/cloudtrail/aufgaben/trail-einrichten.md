[Startseite](../../../README.md) · [CloudTrail](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Alle Änderungen im Konto dauerhaft aufzeichnen (Trail)

**Dienst:** CloudTrail · **Stichwörter:** cloudtrail, trail, audit, protokoll, s3, multi-region, alle regionen, log file validation, protokolldateiprüfung, management events, verwaltungsereignisse

## Aufgabe

Die Sicherheit verlangt, dass alle Verwaltungsaktionen in allen Regionen länger als 90 Tage aufbewahrt werden. Man muss merken können, wenn jemand die Protokolle verändert.

## Lösung

1. **CloudTrail > Trails > Trail erstellen**, Name `konto-audit`.
2. **Neuen S3-Bucket erstellen lassen.** Die Konsole setzt die Bucket Policy dann selbst.
3. **Protokolldateiprüfung einschalten.**
   *Warum:* Damit lässt sich zeigen, ob eine Datei verändert oder gelöscht wurde.
4. SSE-KMS nur, wenn verlangt. Sonst ausschalten, das spart einen Schlüssel.
5. Ereignisse: **Verwaltungsereignisse**, Lesen und Schreiben. Datenereignisse nur, wenn verlangt, sie kosten extra.

Mit der CLI legst du Bucket und Policy selbst an. Vorlage: [Bucket Policy für CloudTrail](../../../Policy/s3/s3-bucket-policy-cloudtrail.md).

```bash
aws cloudtrail create-trail --name konto-audit --s3-bucket-name firma-audit \
  --is-multi-region-trail --enable-log-file-validation
aws cloudtrail start-logging --name konto-audit
```

*Achtung:* Mit der CLI ist der Trail nach dem Anlegen **noch aus**. Erst `start-logging` schaltet ihn ein.

## Prüfen

```bash
aws cloudtrail get-trail-status --name konto-audit \
  --query '[IsLogging,LatestDeliveryTime,LatestDeliveryError]'
# erwartet: IsLogging true, kein Fehler
aws cloudtrail describe-trails --query 'trailList[].[Name,IsMultiRegionTrail,LogFileValidationEnabled]' --output table
```

Nach einigen Minuten liegen im Bucket Dateien unter `AWSLogs/KONTO-ID/CloudTrail/`.

## Wenn es nicht geht

- `InsufficientS3BucketPolicyException` → Bucket Policy fehlt oder nennt den falschen Bucket.
- Keine Dateien → `IsLogging` ist `false`.

## Aufräumen

Trail löschen, dann den Bucket leeren und löschen.
