[Startseite](../../README.md) · [Systems Manager (SSM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Hilfe: Server erscheint nicht in der Liste

## Ziel
Ein Server fehlt im **Fleet Manager**, oder Session Manager meldet `TargetNotConnected`. Meist fehlt die Rolle oder der Weg ins Netz.

## Der Reihe nach prüfen
| Nr. | Nachsehen | Beheben |
|---|---|---|
| 1 | EC2: läuft die Instanz, stimmt die Region? | starten, Region wechseln |
| 2 | Instanz → **Security**: gibt es eine IAM-Rolle? | [Rolle anlegen](../iam/server-darf-auf-aws-zugreifen-rolle-fuer-ec2.md), dann **Actions** → **Security** → **Modify IAM role** |
| 3 | Rolle öffnen: hat sie `AmazonSSMManagedInstanceCore`? | Policy anhängen |
| 4 | Security Group (Firewall): Port 443 **ausgehend** offen? | Regel ergänzen |
| 5 | Subnetz → **Route table**: Weg hinaus? | siehe unten |

**Weg hinaus.** Eines davon muss stimmen:
- `0.0.0.0/0` auf `igw-…` **und** die Instanz hat eine öffentliche IP.
- `0.0.0.0/0` auf `nat-…`.
- [Endpoints](../vpc/s3-und-aws-dienste-ohne-internet-vpc-endpoints.md) für `ssm` und `ssmmessages`, mit Private DNS. Ihre Security Group erlaubt 443 von der Instanz.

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
[Systems Manager einfach erklärt](einfach-erklaert.md) · [Session Manager](auf-den-server-ohne-ssh-session-manager.md) · [AWS: Fehlersuche](https://docs.aws.amazon.com/systems-manager/latest/userguide/fleet-manager-troubleshooting-managed-nodes.html)

---

**Dienst:** SSM, EC2, IAM, VPC · **Stichwörter:** managed node, instanz fehlt, TargetNotConnected, connection lost, ssm agent offline, AmazonSSMManagedInstanceCore, ssmmessages, vpc endpoint, ssm-cli get-diagnostics, Fehlersuche, Systems, Manager
