[Startseite](../../../README.md) · [EC2](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht)

# Defekte Instanz: SSH geht nicht mehr

**Dienst:** EC2 · **Stichwörter:** fehlersuche, troubleshooting, ssh, port 22, connection timed out, permission denied, connection refused, instanz gestoppt, security group, meine ip, öffentliche ip, route table, network acl

## Aufgabe
Ein Server (Instanz) antwortet nicht mehr auf SSH (Anmeldung per Kommandozeile). Finde die Ursache und stelle den Zugang wieder her, nur von deiner eigenen IP.

## Lösung

<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

Die Meldung zeigt, wo du suchst:

| Meldung | Heisst | Punkte |
|---|---|---|
| `Connection timed out` | Das Netz blockt | 1 bis 5 |
| `Connection refused` | SSH läuft nicht | 6 |
| `Permission denied` | Anmeldung ist falsch | 7 |

1. **Läuft die Instanz?** Sonst starten und die öffentliche IP neu ablesen, sie wechselt.
2. **Öffentliche IP da?** Sonst [Elastic IP](../elastic-ip-zuweisen.md) (feste Adresse) zuweisen.
3. **Security Group** (Firewall): eingehend SSH, Port 22, Quelle **Meine IP**. Nicht `0.0.0.0/0`.
4. **Route Table** (Wegweiser) des Subnetzes: `0.0.0.0/0` zeigt auf ein Internet Gateway, und das Gateway hängt an der VPC.
5. **Network ACL** (Firewall des Subnetzes): eingehend 22 erlaubt, ausgehend `1024-65535` erlaubt.
6. **Statusprüfungen und Systemprotokoll:** Instanz → Aktionen → Überwachen und Fehler beheben.
7. **Anmeldung:** Benutzer `ec2-user` (Amazon Linux), `ubuntu` (Ubuntu) oder der aus der Aufgabe. Schlüsseldatei mit `chmod 400` schützen.

Es können **mehrere** Fehler eingebaut sein. Nach jeder Korrektur neu testen.

</details>

## Prüfen
`ssh -i SCHLUESSEL.pem BENUTZER@ÖFFENTLICHE-IP`, danach zeigt `whoami` den Benutzer.

## Wenn es nicht geht
- Vorher ging es, jetzt nicht → Deine eigene IP hat gewechselt (anderes WLAN, VPN).
- Passwort wird nicht abgefragt → Der Server erlaubt nur Schlüssel. Mit [Session Manager](../../ssm/session-manager-statt-ssh.md) auf die Instanz und die SSH-Einstellungen prüfen.

## Mehr dazu
[EC2 einfach erklärt](../einfach-erklaert.md) · [Instanz nicht erreichbar](../../vpc/fehlersuche-instanz-nicht-erreichbar.md) · Passt zur offiziellen Beispielaufgabe: <https://skills53.ch/regionals/training/example-tasks/basic-compute/>
