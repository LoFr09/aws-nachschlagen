[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler)

# EventBridge einfach erklärt

**Dienst:** EventBridge · **Stichwörter:** eventbridge, einfach erklärt, überblick, ereignis, event, regel, zeitplan, scheduler, automatisch reagieren, serverless, unbekannte aufgabe

## Ziel
EventBridge ist wie ein Bewegungsmelder: Passiert etwas in AWS, startet es etwas anderes. Der Scheduler darin ist der Wecker.

## Wörter
| Wort | Heisst |
|---|---|
| Event | Meldung: etwas ist passiert |
| Event Bus | Kanal, auf dem Events ankommen |
| Rule (Regel) | wenn dieses Event, dann dieses Ziel |
| Event Pattern | das Muster, das passen muss |
| Target | was gestartet wird |

## Was nehme ich?
| In der Aufgabe steht | Nimm |
|---|---|
| «Sobald», «wenn etwas passiert» | [Regel](regel-mit-event-pattern.md) |
| Mail, wenn eine Instanz stoppt | [Regel mit SNS](aufgaben/mail-wenn-instanz-stoppt.md) |
| Datei in S3 löst etwas aus | [S3-Events](s3-events-ueber-eventbridge.md) |
| Jeden Tag um 6 Uhr | [Zeitplan](regel-mit-zeitplan.md) |
| Einmal am 1. März | [Einmal](scheduler-einmal-mit-zeitzone.md) |
| Server abends ausschalten | [EC2 stoppen](ec2-abends-stoppen-morgens-starten.md) |
| Eigenes Programm meldet etwas | [Eigener Bus](eigener-event-bus-und-events-senden.md) |
| Zentral in anderem Konto sammeln | [Anderes Konto](events-in-anderes-konto-oder-region.md) |
| Webadresse aufrufen | [API Destination](api-destination-webhook.md) |
| Queue mit Ziel verbinden, ohne Code | [Pipe](pipes-von-sqs-zu-step-functions.md) |
| Events nochmals | [Archiv](archiv-und-replay.md) |
| Schwellwert, z. B. CPU über 80 % | [CloudWatch-Alarm](../cloudwatch/alarm-mit-sns.md) |

## Neue Aufgabe? So gehst du vor
1. Ereignis oder Uhrzeit? Regel oder Scheduler.
2. Ziel zuerst anlegen und einzeln testen.
3. Muster schreiben: [Filter zum Abschreiben](event-pattern-filter-varianten.md).
4. Muster unklar? Events [in ein Log schreiben](regel-schreibt-in-cloudwatch-logs.md) und ansehen.

## Prüfen
Ereignis auslösen. Regel → **Monitoring**: `Invocations` steigt, und das Ziel ist gelaufen.

## Typische Fehler
- Falscher Bus → AWS-Dienste senden an `default`.
- Falsche Stunde → UTC statt `Europe/Zurich`.
- Regel löst aus, Ziel nicht → Recht fehlt.
- Sonst → [Fehlersuche](fehlersuche-regel-loest-nicht-aus.md).
