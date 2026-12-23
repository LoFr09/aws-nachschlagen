[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# CPU-Alarm, der eine Mail schickt und eine Instanz dazunimmt

**Dienst:** CloudWatch, SNS, EC2 Auto Scaling · **Stichwörter:** cloudwatch alarm, cpuutilization, autoscalinggroupname, sns, mail, email, pendingconfirmation, einfache skalierung, simple scaling, plus eine instanz, alarm testen, set-alarm-state, period 300

## Ziel

Steigt die CPU der Auto-Scaling-Gruppe über einen Wert, kommt eine Mail und eine Instanz mehr.

## Voraussetzungen

Eine laufende Auto-Scaling-Gruppe, siehe [Load Balancer mit Auto Scaling](load-balancer-mit-auto-scaling.md). Das Maximum muss höher sein als die gewünschte Zahl.

## Schritte

1. **SNS > Themen:** Standard-Thema erstellen, Abonnement mit Protokoll **E-Mail** anlegen.
2. **Mail öffnen und bestätigen.** Vorher kommt nichts an.
3. **CloudWatch > Alarme > Alarm erstellen:** Metrik EC2 > **Nach Auto-Scaling-Gruppe** > `CPUUtilization` der eigenen Gruppe.
4. Statistik **Durchschnitt**, Zeitraum **5 Minuten**, grösser als z. B. `60`.
   *Warum Durchschnitt:* Er schaut auf die ganze Gruppe. Maximum nimmt nur den höchsten Wert.
   *Warum 5 Minuten:* Das Standard-Monitoring liefert nur alle 5 Minuten einen Wert.
5. Aktion: im Zustand **Alarm** an das SNS-Thema senden. Alarm erstellen.
6. **EC2 > Auto-Scaling-Gruppen > Gruppe > Automatische Skalierung:** dynamische Richtlinie, Typ **Einfache Skalierung**, den Alarm wählen, `1` Kapazitätseinheit **hinzufügen**.
7. Kontrolle: **Alarm > Tab Aktionen** zeigt SNS **und** Skalierung.

## Alarm testen ohne Last

**Weg 1, Konsole:** Alarm bearbeiten, Schwelle kurz auf fast `0` setzen, warten bis «Alarm» steht, danach **zurück auf den richtigen Wert**.

**Weg 2, CLI:** setzt den Zustand für kurze Zeit von Hand. Bei der nächsten Auswertung springt er zurück.

```bash
aws cloudwatch set-alarm-state --alarm-name cpu-hoch \
  --state-value ALARM --state-reason "Test"
```

## Prüfen, ob es geht

1. Alarm > Verlauf: Wechsel in den Zustand «Alarm».
2. Mail ist da.
3. Auto-Scaling-Gruppe > Aktivität: gewünschte Kapazität um 1 höher, neue Instanz läuft.

## Typische Fehler

- Keine Mail → Abonnement steht noch auf «Bestätigung ausstehend». Auch im Spam schauen.
- Alarm da, aber keine neue Instanz → Maximum schon erreicht oder die Skalierungsrichtlinie fehlt beim Alarm.
- «Unzureichende Daten» → 5 Minuten warten oder die Metrik hat die falsche Gruppe.
- Es kommen immer mehr Instanzen → Schwelle nach dem Test nicht zurückgestellt.

## Aufräumen

Alarm, Skalierungsrichtlinie, SNS-Abonnement und Thema löschen. Danach die Auto-Scaling-Gruppe mit allem, was dazugehört.

## Mehr dazu

- [Alarm mit SNS, mit CLI](../cloudwatch/alarm-mit-sns.md)
- [Skalierung mit echter Last testen](../auto-scaling/skalierung-mit-last-testen.md)
- [Target Tracking auf CPU](../auto-scaling/target-tracking-cpu.md)
