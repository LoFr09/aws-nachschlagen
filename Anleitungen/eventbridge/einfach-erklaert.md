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
| «Sobald», «wenn etwas passiert» | [Auf ein Ereignis reagieren (Regel)](auf-ein-ereignis-reagieren-regel.md) |
| Mail, wenn eine Instanz stoppt | [Mail, wenn ein Server stoppt](aufgaben/mail-wenn-ein-server-stoppt.md) |
| Datei in S3 löst etwas aus | [Mail, wenn eine Datei kommt oder gelöscht wird](mail-wenn-eine-datei-kommt-oder-geloescht-wird.md) |
| Jeden Tag um 6 Uhr | [Etwas regelmässig starten (Zeitplan)](etwas-regelmaessig-starten-zeitplan.md) |
| Einmal am 1. März | [Etwas einmal zu einer bestimmten Zeit starten](etwas-einmal-zu-einer-bestimmten-zeit-starten.md) |
| Server abends ausschalten | [Server abends aus, morgens ein](server-abends-aus-morgens-ein.md) |
| Eigenes Programm meldet etwas | [Eigene Ereignisse senden (Event Bus)](eigene-ereignisse-senden-event-bus.md) |
| Zentral in anderem Konto sammeln | [Ereignisse an anderes Konto oder Region schicken](ereignisse-an-anderes-konto-oder-region-schicken.md) |
| Webadresse aufrufen | [Fremde Webadresse aufrufen (Webhook)](fremde-webadresse-aufrufen-webhook.md) |
| Queue mit Ziel verbinden, ohne Code | [Nachricht aus Queue startet einen Ablauf (Pipe)](nachricht-aus-queue-startet-einen-ablauf-pipe.md) |
| Events nochmals | [Ereignisse aufheben und nochmals abspielen](ereignisse-aufheben-und-nochmals-abspielen.md) |
| Schwellwert, z. B. CPU über 80 % | [Mail bei zu hohem Wert (Alarm)](../cloudwatch/mail-bei-zu-hohem-wert-alarm.md) |

## Neue Aufgabe? So gehst du vor
1. Ereignis oder Uhrzeit? Regel oder Scheduler.
2. Ziel zuerst anlegen und einzeln testen.
3. Muster schreiben: [Filter zum Abschreiben](filter-zum-abschreiben-event-pattern.md).
4. Muster unklar? Events [in ein Log schreiben](ereignisse-ansehen-in-logs-schreiben.md) und ansehen.

## Prüfen
Ereignis auslösen. Regel → **Monitoring**: `Invocations` steigt, und das Ziel ist gelaufen.

## Typische Fehler
- Falscher Bus → AWS-Dienste senden an `default`.
- Falsche Stunde → UTC statt `Europe/Zurich`.
- Regel löst aus, Ziel nicht → Recht fehlt.
- Sonst → [Fehlersuche](hilfe-regel-startet-nicht.md).

---

**Dienst:** EventBridge · **Stichwörter:** eventbridge, einfach erklärt, überblick, ereignis, event, regel, zeitplan, scheduler, automatisch reagieren, serverless, unbekannte aufgabe
