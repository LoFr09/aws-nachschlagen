[Startseite](../../README.md) · [EventBridge und Scheduler](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# EventBridge einfach erklärt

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
| «Sobald», «wenn etwas passiert» | [Regel erstellen](regel-erstellen.md) |
| Mail, wenn eine Instanz stoppt | [Server Mail](aufgaben/server-mail.md) |
| Datei in S3 löst etwas aus | [S3 Mail](s3-mail.md) |
| Jeden Tag um 6 Uhr | [Zeitplan](zeitplan.md) |
| Einmal am 1. März | [Einmal starten](einmal-starten.md) |
| Server abends ausschalten | [Server Zeitplan](server-zeitplan.md) |
| Eigenes Programm meldet etwas | [Eigene Ereignisse](eigene-ereignisse.md) |
| Zentral in anderem Konto sammeln | [Anderes Konto](anderes-konto.md) |
| Webadresse aufrufen | [Webhook](webhook.md) |
| Queue mit Ziel verbinden, ohne Code | [Pipe](pipe.md) |
| Events nochmals | [Archiv](archiv.md) |
| Schwellwert, z. B. CPU über 80 % | [Alarm Mail](../cloudwatch/alarm-mail.md) |

## Neue Aufgabe? So gehst du vor
1. Ereignis oder Uhrzeit? Regel oder Scheduler.
2. Ziel zuerst anlegen und einzeln testen.
3. Muster schreiben: [Filter zum Abschreiben](filter-beispiele.md).
4. Muster unklar? Events [in ein Log schreiben](ereignisse-loggen.md) und ansehen.

## Prüfen
Ereignis auslösen. Regel → **Monitoring**: `Invocations` steigt, und das Ziel ist gelaufen.

## Typische Fehler
- Falscher Bus → AWS-Dienste senden an `default`.
- Falsche Stunde → UTC statt `Europe/Zurich`.
- Regel löst aus, Ziel nicht → Recht fehlt.
- Sonst → [Fehlersuche](hilfe-regel.md).

---

**Dienst:** EventBridge · **Stichwörter:** eventbridge, einfach erklärt, überblick, ereignis, event, regel, zeitplan, scheduler, automatisch reagieren, serverless, unbekannte aufgabe
