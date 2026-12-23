[Startseite](../../../README.md) · [Systems Manager (SSM)](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Private Datenbank vom eigenen PC erreichen, ohne offenen Port

**Dienst:** Systems Manager · **Stichwörter:** session manager, port forwarding, portweiterleitung, tunnel, rds, private datenbank, bastion, aws-startportforwardingsessiontoremotehost, session manager plugin

## Aufgabe

Eine Datenbank liegt in privaten Subnetzen. Du sollst von deinem PC darauf zugreifen, ohne sie öffentlich zu machen und ohne SSH-Port.

## Lösung

*Idee:* Eine Instanz in der VPC dient als Zwischenstation. Session Manager baut den Tunnel, nach aussen ist kein Port offen.

1. **Instanz in derselben VPC** mit einer Rolle, die `AmazonSSMManagedInstanceCore` hat. Sie braucht ausgehend Port 443 (Internet, NAT oder [VPC Endpoints](../../vpc/vpc-endpoints-s3-und-ssm.md)). Eingehend braucht sie **nichts**.
2. **Security Group der Datenbank:** Port 5432 (PostgreSQL) oder 3306 (MySQL) von der Security Group dieser Instanz.
3. Auf dem PC das **Session Manager Plugin** installieren.
4. Tunnel öffnen und das Fenster offen lassen:

```bash
aws ssm start-session --target i-0123456789abcdef0 \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["DB-ENDPUNKT"],"portNumber":["5432"],"localPortNumber":["15432"]}'
```

5. In einem zweiten Fenster mit `localhost` verbinden:

```bash
psql "host=localhost port=15432 user=dbadmin dbname=webshop sslmode=require"
```

## Prüfen

`select version();` antwortet. Bei der Datenbank steht «Öffentlich zugänglich: Nein».

## Wenn es nicht geht

- `TargetNotConnected` → Instanz ist in Session Manager nicht online. Rolle und Weg auf Port 443 prüfen.
- `SessionManagerPlugin is not found` → Plugin fehlt auf dem PC.
- Tunnel steht, aber die Verbindung hängt → Security Group der Datenbank.

## Aufräumen

Sitzung beenden, Instanz beenden, Regel aus der Security Group nehmen.
