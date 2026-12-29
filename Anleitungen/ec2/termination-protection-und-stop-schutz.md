[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Instanz gegen Löschen und Stoppen schützen

**Dienst:** EC2 · **Stichwörter:** termination protection, stop protection, löschschutz, stoppschutz, disableApiTermination, disableApiStop, instanz lässt sich nicht löschen

## Ziel
Niemand kann die Instanz (virtueller Server) aus Versehen löschen oder stoppen.

## Voraussetzungen
Eine [Instanz `web-1`](webserver-mit-user-data-und-imdsv2.md). Bei Spot-Instanzen (billige Server auf Zeit) geht der Schutz nicht.

## Schritte in der Konsole
1. EC2 → **Instances** → `web-1` markieren.
2. **Actions** → **Instance settings** → **Change termination protection** → **Enable** → **Save**.
3. **Actions** → **Instance settings** → **Change stop protection** → **Enable** → **Save**.

Bei einer neuen Instanz: **Advanced details** → **Termination protection** und **Stop protection** auf **Enable**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| nur gegen Löschen | nur Schritt 2 |
| Server in einer Auto Scaling Group | [Scale-in-Schutz](../auto-scaling/instanz-schutz-und-standby.md) |
| Benutzer sollen gar nicht löschen dürfen | Recht `ec2:TerminateInstances` in der [Policy](../iam/eigene-policy-anlegen-und-anhaengen.md) weglassen |

## Prüfen
1. Schritte 2 und 3 nochmals öffnen: Beide stehen auf **Enable**.
2. Erst dann **Instance state** → **Stop instance** versuchen: Es kommt ein Fehler, die Instanz läuft weiter.

## Typische Fehler
- Stack oder VPC lässt sich nicht löschen → Schutz zuerst ausschalten.
- Auto Scaling beendet die Instanz trotzdem → Dort gilt nur der Scale-in-Schutz.
- `shutdown` auf dem Server stoppt ihn trotzdem → Davor schützt die Einstellung nicht.

## Aufräumen
Beide Schutz-Einstellungen gleich wie oben ausschalten, dann die Instanz beenden. Sie kostet, solange sie läuft.

## Mehr dazu
[EC2 einfach erklärt](einfach-erklaert.md) · [AWS: Termination Protection](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Using_ChangingDisableAPITermination.html) · [AWS: Stop Protection](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-stop-protection.html)
