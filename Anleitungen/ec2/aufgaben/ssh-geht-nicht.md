[Startseite](../../../README.md) · [EC2](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung-der-reihe-nach-prüfen) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht)

# Defekte Instanz: SSH geht nicht mehr

**Dienst:** EC2 · **Stichwörter:** fehlersuche, troubleshooting, ssh, port 22, connection timed out, permission denied, connection refused, instanz gestoppt, security group, meine ip, öffentliche ip, route table, network acl

## Aufgabe

Eine Instanz antwortet nicht mehr auf SSH. Finde die Ursache und stelle den Zugang wieder her, nur von deiner eigenen IP.

## Lösung: der Reihe nach prüfen

Die Fehlermeldung zeigt, wo du suchen musst:

| Meldung | Bedeutung |
|---|---|
| `Connection timed out` | Das Netz blockt. Punkte 1 bis 5. |
| `Connection refused` | Die Instanz ist erreichbar, aber SSH läuft nicht. Punkt 6. |
| `Permission denied` | Das Netz ist gut, die Anmeldung falsch. Punkt 7. |

1. **Läuft sie?** Status «Wird ausgeführt», sonst starten. Danach die öffentliche IP neu ablesen, sie wechselt.
2. **Öffentliche IP da?** Wenn nicht: Elastic IP zuweisen.
3. **Security Group:** eingehend SSH Port 22, Quelle **Meine IP**. Nicht `0.0.0.0/0`.
4. **Route Table des Subnetzes:** `0.0.0.0/0` auf ein Internet Gateway, und das Gateway hängt an der VPC.
5. **Network ACL:** eingehend 22 erlaubt, ausgehend `1024-65535` erlaubt.
6. **Statusprüfungen und Systemprotokoll** ansehen: Instanz > Aktionen > Überwachen und Fehler beheben.
7. **Anmeldung:** richtiger Benutzer (Amazon Linux `ec2-user`, Ubuntu `ubuntu`) oder der aus der Aufgabe. Schlüsseldatei mit `chmod 400`.

Es können **mehrere** Fehler eingebaut sein. Nach jeder Korrektur neu testen und weitersuchen.

```bash
ID=i-0123456789abcdef0
aws ec2 describe-instances --instance-ids $ID \
  --query 'Reservations[0].Instances[0].{Status:State.Name,IP:PublicIpAddress,Subnetz:SubnetId,SG:SecurityGroups[].GroupId}'
aws ec2 start-instances --instance-ids $ID
aws ec2 authorize-security-group-ingress --group-id sg-0123456789abcdef0 \
  --protocol tcp --port 22 --cidr $(curl -s https://checkip.amazonaws.com)/32
```

## Prüfen

`ssh BENUTZER@ÖFFENTLICHE-IP`, danach `whoami` und `ls`.

## Wenn es nicht geht

- Vorher ging es, jetzt nicht mehr → deine eigene IP hat gewechselt (anderes WLAN, VPN).
- Passwort wird nicht abgefragt → der Server erlaubt nur Schlüssel. Mit Session Manager auf die Instanz und die SSH-Einstellungen prüfen.

Mehr: [Instanz nicht erreichbar](../../vpc/fehlersuche-instanz-nicht-erreichbar.md)

Passt zur offiziellen Beispielaufgabe: <https://skills53.ch/regionals/training/example-tasks/basic-compute/>
