[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Elastic IP anlegen und einer Instanz zuweisen

**Dienst:** EC2 · **Stichwörter:** elastic ip, eip, feste ip, statische ip, allocate-address, associate-address, release-address, öffentliche ip bleibt, kosten

## Ziel
Eine feste öffentliche IPv4-Adresse reservieren und an eine Instanz hängen, damit die Adresse nach Stop und Start gleich bleibt.

## Voraussetzungen
- Eine laufende Instanz in einem öffentlichen Subnet (Route `0.0.0.0/0` zum Internet Gateway): [webserver-mit-user-data-und-imdsv2.md](webserver-mit-user-data-und-imdsv2.md)

## Schritte in der Konsole
1. EC2 → Network & Security → **Elastic IPs** → **Allocate Elastic IP address**.
2. Amazon's pool of IPv4 addresses lassen, optional Tag `Name` = `web-eip`, **Allocate**.
3. Adresse markieren → **Actions** → **Associate Elastic IP address**.
4. **Resource type:** Instance, Instanz `web-1` wählen → **Associate**.

## Schritte mit der CLI
```bash
# Adresse reservieren
ALLOC_ID=$(aws ec2 allocate-address --domain vpc \
  --tag-specifications 'ResourceType=elastic-ip,Tags=[{Key=Name,Value=web-eip}]' \
  --query AllocationId --output text)

# An die Instanz hängen
ASSOC_ID=$(aws ec2 associate-address --instance-id "$INSTANCE_ID" \
  --allocation-id "$ALLOC_ID" --query AssociationId --output text)
```

## Prüfen, ob es geht
```bash
aws ec2 describe-addresses --allocation-ids "$ALLOC_ID" \
  --query 'Addresses[0].[PublicIp,InstanceId]' --output text
aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text
```
Erwartet: Beide Befehle zeigen dieselbe IP. Die frühere automatische Public IP ist durch die Elastic IP ersetzt. `curl http://<Elastic-IP>` liefert die Webseite.

## Typische Fehler
- Instanz nicht erreichbar über die Elastic IP → Subnet ohne Route zum Internet Gateway oder Port 80 zu → Route Table und Security Group prüfen.
- Rechnung läuft weiter nach dem Löschen der Instanz → Elastic IP wurde nicht freigegeben → `release-address`.
- `release-address` scheitert → Adresse ist noch zugewiesen → zuerst `disassociate-address`.

## Aufräumen
Reihenfolge: zuerst lösen, dann freigeben.
```bash
aws ec2 disassociate-address --association-id "$ASSOC_ID"
aws ec2 release-address --allocation-id "$ALLOC_ID"
```
Beim Aufräumen des Kontos immer `aws ec2 describe-addresses` laufen lassen. Vergessene Elastic IPs kosten Geld.

## Passende Policys
- [../../Policy/ec2/ec2-nur-lesen.md](../../Policy/ec2/ec2-nur-lesen.md)
