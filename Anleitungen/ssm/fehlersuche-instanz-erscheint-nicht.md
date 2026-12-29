[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Der Reihe nach prüfen](#der-reihe-nach-prüfen) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Fehlersuche: Instanz erscheint nicht in Systems Manager

**Dienst:** SSM, EC2, IAM, VPC · **Stichwörter:** managed node, instanz fehlt, TargetNotConnected, connection lost, ssm agent offline, AmazonSSMManagedInstanceCore, ssmmessages, vpc endpoint, ssm-cli get-diagnostics

## Ziel
Ein Server fehlt im **Fleet Manager**, oder Session Manager meldet `TargetNotConnected`. Meist fehlt die Rolle oder der Weg ins Netz.

## Der Reihe nach prüfen
| Nr. | Nachsehen | Beheben |
|---|---|---|
| 1 | EC2: läuft die Instanz, stimmt die Region? | starten, Region wechseln |
| 2 | Instanz → **Security**: gibt es eine IAM-Rolle? | [Rolle anlegen](../iam/rolle-fuer-ec2-mit-instance-profile.md), dann **Actions** → **Security** → **Modify IAM role** |
| 3 | Rolle öffnen: hat sie `AmazonSSMManagedInstanceCore`? | Policy anhängen |
| 4 | Security Group (Firewall): Port 443 **ausgehend** offen? | Regel ergänzen |
| 5 | Subnetz → **Route table**: Weg hinaus? | siehe unten |

**Weg hinaus.** Eines davon muss stimmen:
- `0.0.0.0/0` auf `igw-…` **und** die Instanz hat eine öffentliche IP.
- `0.0.0.0/0` auf `nat-…`.
- [Endpoints](../vpc/vpc-endpoints-s3-und-ssm.md) für `ssm` und `ssmmessages`, mit Private DNS. Ihre Security Group erlaubt 443 von der Instanz.

**Danach die Instanz neu starten** (**Instance state** → **Reboot instance**), sonst wartest du lange.

**Immer noch nicht da?** Der SSM Agent (Programm von AWS) läuft vielleicht nicht. Per SSH oder EC2 Serial Console:
```bash
sudo systemctl enable --now amazon-ssm-agent
sudo ssm-cli get-diagnostics --output table
```
Zeilen mit `Failed` nennen den Grund.

## Prüfen
**Fleet Manager**: Die Instanz ist **Online**.

## Typische Fehler
- **Connection lost** → sie war schon da. Instanz gestoppt oder Netz geändert.
- Run Command geht, Session Manager nicht → Endpoint `ssmmessages` fehlt.
- Eigenes Image oder Ubuntu Minimal → SSM Agent ist nicht installiert.

## Aufräumen
Nichts. Endpoints nur zum Testen wieder löschen, sie kosten laufend.

## Mehr dazu
[Systems Manager einfach erklärt](einfach-erklaert.md) · [Session Manager](session-manager-statt-ssh.md) · [AWS: Fehlersuche](https://docs.aws.amazon.com/systems-manager/latest/userguide/fleet-manager-troubleshooting-managed-nodes.html)
