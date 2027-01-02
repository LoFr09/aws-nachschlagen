[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# Interne Zone

## Ziel
Eine private Zone ist ein internes Telefonbuch. Hier gilt `firma.internal` in zwei VPCs (eigenen Netzen).

Das bringt nur die Namen. Für die Verbindung braucht es [VPC Peering](../vpc/peering.md) oder ein [Transit Gateway](../vpc/transit-gateway.md).

## Voraussetzungen
In beiden VPCs sind **DNS hostnames** und **DNS resolution** an: [Einschalten](../vpc/dns-einschalten.md).

## Schritte in der Konsole
1. Route 53 → **Hosted zones** → **Create hosted zone** → `firma.internal`, **Private hosted zone**, Region und `vpc-a` → **Create hosted zone**.
2. Zone in der Liste markieren → **Edit**.
3. **Add VPC** → Region und `vpc-b` → **Save changes**.
4. Zone öffnen → **Create record** → `db`, Typ **A**, Value `10.0.11.25` → **Create records**.

## VPC in einem anderen Konto
Das geht nur mit CloudShell (Terminal in der Konsole). Zonen-ID und VPC-ID ersetzen.

Im Konto mit der Zone:
```bash
aws route53 create-vpc-association-authorization --hosted-zone-id Z0123456789ABCDEFGHIJ \
  --vpc VPCRegion=eu-central-1,VPCId=vpc-0bbbbbbbbbbbbbbbb
```
Im Konto mit der VPC:
```bash
aws route53 associate-vpc-with-hosted-zone --hosted-zone-id Z0123456789ABCDEFGHIJ \
  --vpc VPCRegion=eu-central-1,VPCId=vpc-0bbbbbbbbbbbbbbbb
```
Danach im ersten Konto die Erlaubnis löschen. Die Verknüpfung bleibt:
```bash
aws route53 delete-vpc-association-authorization --hosted-zone-id Z0123456789ABCDEFGHIJ \
  --vpc VPCRegion=eu-central-1,VPCId=vpc-0bbbbbbbbbbbbbbbb
```

## Prüfen
Auf einer Instanz in `vpc-b`: `getent hosts db.firma.internal`. Erwartet: `10.0.11.25`.

## Typische Fehler
- Keine Antwort in `vpc-b` → DNS ist dort aus.
- Name geht, Verbindung nicht → Peering, Route oder Security Group fehlt.
- `NotAuthorizedException` → erster Befehl im Konto mit der Zone fehlt.
- `ConflictingDomainExists` → VPC hängt schon an einer Zone mit gleichem Namen.

## Aufräumen
Einträge, dann Zone löschen. Sie kostet pro Monat.

## Mehr dazu
[Route 53 einfach erklärt](einfach-erklaert.md) · [Ganzer Ablauf](../ablaeufe/interne-namen.md) · [AWS-Doku](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zone-private-associate-vpcs.html)

---

**Dienst:** Route 53 · **Stichwörter:** route53, private hosted zone, privat gehostete zone, mehrere vpcs, vpc verknüpfen, associate-vpc-with-hosted-zone, anderes konto, cross account, create-vpc-association-authorization, notauthorizedexception, interner name, nxdomain, Interne Namen in mehreren Netzen (Private Hosted Zone)
