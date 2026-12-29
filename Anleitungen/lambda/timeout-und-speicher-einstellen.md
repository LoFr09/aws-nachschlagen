[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Timeout und Speicher einstellen

**Dienst:** Lambda · **Stichwörter:** lambda, timeout, memory, speicher, memory-size, task timed out, Runtime.OutOfMemory, signal killed, max memory used, report zeile, langsam, cpu, 128 mb

## Ziel
Das Timeout sagt, wann Lambda abbricht. Der Speicher bestimmt auch, wie schnell die Funktion rechnet. Mehr Speicher gibt mehr CPU.

## Voraussetzungen
[Funktion `report-schreiber`](funktion-mit-eigener-rolle-erstellen.md)

## Schritte in der Konsole
1. Lambda → `report-schreiber` → **Configuration** → **General configuration** → **Edit**.
2. **Memory** `512`.
3. **Timeout** `0 min 30 sec`.
4. **Save**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Timeout | Standard 3 s, höchstens 1800 s (30 Minuten) |
| Speicher | Standard 128 MB, höchstens 10240 MB |
| Eine ganze CPU | **Memory** `1769` |
| Grosse Dateien zwischenspeichern | **Ephemeral storage** (Ordner `/tmp`), 512 bis 10240 MB |
| Arbeit dauert noch länger | [Einmaliger ECS-Task](../ecs/einmaligen-task-starten.md) |

## Prüfen
Tab **Test** → **Test** → Zeile `REPORT` lesen:
- `Duration` nahe am Timeout → Timeout erhöhen.
- `Max Memory Used` nahe an `Memory Size` → Speicher erhöhen.

## Typische Fehler
- `Task timed out after 3.00 seconds` → Timeout erhöhen. In einer VPC zuerst [das Netz prüfen](lambda-in-vpc.md).
- `Runtime.OutOfMemory` oder `signal: killed` → Speicher erhöhen.
- SQS-Nachrichten kommen doppelt → [Visibility Timeout der Queue erhöhen](../sqs/visibility-timeout-richtig-setzen.md), am besten vor dem Timeout der Funktion.

## Aufräumen
Zurück auf `128` MB und 3 Sekunden. Mehr Speicher kostet pro Sekunde Laufzeit mehr.

## Mehr dazu
[Lambda einfach erklärt](einfach-erklaert.md) · [Testen und Logs](test-event-und-logs-pruefen.md) · [AWS: Timeout](https://docs.aws.amazon.com/lambda/latest/dg/configuration-timeout.html) · [AWS: Speicher](https://docs.aws.amazon.com/lambda/latest/dg/configuration-memory.html)
