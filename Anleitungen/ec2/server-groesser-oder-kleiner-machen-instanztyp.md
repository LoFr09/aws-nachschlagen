[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Server grösser oder kleiner machen (Instanztyp)

## Ziel
Einen Server grösser oder kleiner machen, hier von `t3.micro` auf `t3.small`. Er ist dabei kurz aus.

## Voraussetzungen
- Eine [Instanz `web-1`](webserver-mit-startskript-user-data.md) (virtueller Server)
- Die öffentliche IP ändert sich beim Stoppen. Soll sie bleiben, zuerst eine [Elastic IP](feste-ip-adresse-fuer-einen-server-elastic-ip.md) zuweisen.

## Schritte in der Konsole
1. EC2 → **Instances** → `web-1` markieren.
2. **Instance state** → **Stop instance** → **Stop**.
3. Warten, bis `Stopped` steht.
4. **Actions** → **Instance settings** → **Change instance type**.
5. **Instance type** `t3.small` wählen → **Change**.
6. **Instance state** → **Start instance**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Speicherplatz ist voll | [Volume vergrössern](../ebs/festplatte-vergroessern-ebs.md) statt Typ ändern |
| ohne Ausfall, mehr Leistung | mehr Server: [Auto Scaling](../auto-scaling/einfach-erklaert.md) |
| Server in einer Auto Scaling Group | [Launch-Template-Version wechseln](../auto-scaling/neue-server-mit-anderer-vorlage-starten.md) |
| ARM (`t4g`) statt `t3` | Neue Instanz mit ARM-AMI (Abbild) starten |

## Prüfen
1. `web-1` zeigt `t3.small` und `Running`.
2. Die Webseite kommt unter der neuen öffentlichen IP.

## Typische Fehler
- Menüpunkt ist grau → Warten, bis die Instanz `Stopped` ist.
- Webseite weg → Neue öffentliche IP benutzen.
- Typ fehlt in der Liste → Andere Prozessorart. Neue Instanz mit passendem AMI starten.
- Instanz startet nicht → Alten Typ wieder einstellen.

## Aufräumen
Grössere Typen kosten mehr. Zurück geht es mit denselben Schritten.

## Mehr dazu
[EC2 einfach erklärt](einfach-erklaert.md) · [AWS: Instanztyp ändern](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/change-instance-type-of-ebs-backed-instance.html) · [AWS: Welche Typen passen](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/resize-limitations.html)

---

**Dienst:** EC2 · **Stichwörter:** instanztyp ändern, resize, change instance type, vertikal skalieren, t3.micro, t3.small, stop start, modify-instance-attribute, architektur, x86_64, arm64, EC2-Instanz
