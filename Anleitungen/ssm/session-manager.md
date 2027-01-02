[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Session Manager

## Ziel
Du öffnest eine Befehlszeile auf dem Server direkt im Browser. Kein offener Port, kein Schlüssel, keine öffentliche Adresse nötig.

## Voraussetzungen
Alle drei müssen stimmen:
1. **SSM Agent** (kleines Programm von AWS) läuft. Bei Amazon Linux 2023 ist er schon da.
2. Die Instanz hat eine [Rolle](../iam/ec2-rolle.md) mit `AmazonSSMManagedInstanceCore`.
3. Die Instanz kommt auf Port 443 hinaus: Internet, [NAT Gateway](../vpc/nat-gateway.md) oder [Endpoints](../vpc/vpc-endpoints.md).

Eingehend braucht die Security Group (Firewall) **nichts**.

## Schritte in der Konsole
1. EC2 → **Instances** → Instanz wählen → **Connect**.
2. Tab **Session Manager** → **Connect**.
3. Befehle eingeben. Für Admin-Befehle `sudo` davor.
4. Beenden mit `exit` oder **Terminate**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Nimm |
|---|---|
| Instanz ohne Internet | Endpoints für `ssm` und `ssmmessages`, bei altem Agent auch `ec2messages` |
| Windows mit Bildschirm | **Fleet Manager** → Instanz → **Node actions** → **Connect with Remote Desktop** |
| Befehl auf vielen Servern | [Run Command](run-command.md) |
| Sitzungen aufzeichnen | [Logs einschalten](sitzung-aufzeichnen.md) |
| nur bestimmte Personen dürfen | [Policy für Benutzer](../../Policy/ec2/session-benutzer.md) |

## Prüfen
`whoami` zeigt `ssm-user`. In der Security Group steht kein Port 22.

## Typische Fehler
- **Connect** ist grau → Voraussetzung 2 oder 3 fehlt: [Fehlersuche](hilfe-server.md).
- Rolle gerade erst angehängt → einige Minuten warten oder Instanz neu starten.
- Privat und NAT Gateway neu → zuerst das NAT Gateway fertig, dann die Instanz starten.

## Aufräumen
Sitzung beenden. NAT Gateway und Endpoints kosten laufend.

## Mehr dazu
[Systems Manager einfach erklärt](einfach-erklaert.md) · [AWS: Sitzung starten](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-sessions-start.html)

---

**Dienst:** SSM · **Stichwörter:** session manager, ssm, kein ssh, port 22 zu, start-session, managed node, ssm agent, AmazonSSMManagedInstanceCore, ping status online, vpc endpoint, ssmmessages, ec2messages, Mit, Instanz, Auf den Server ohne SSH (Session Manager)
