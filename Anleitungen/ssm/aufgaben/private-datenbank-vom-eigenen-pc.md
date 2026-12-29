[Startseite](../../../README.md) · [Systems Manager (SSM)](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Private Datenbank vom eigenen PC erreichen, ohne offenen Port

**Dienst:** Systems Manager · **Stichwörter:** session manager, port forwarding, portweiterleitung, tunnel, rds, private datenbank, bastion, aws-startportforwardingsessiontoremotehost, session manager plugin

## Aufgabe
Eine Datenbank liegt in privaten Subnetzen. Du sollst sie von deinem PC aus erreichen. Sie darf nicht öffentlich werden, und kein SSH-Port darf offen sein.

## Lösung
<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

Die Idee: Eine Instanz im selben Netz leitet dich weiter. Session Manager baut den Tunnel dorthin.

1. EC2-Instanz in derselben VPC starten, mit einer [Rolle](../../iam/rolle-fuer-ec2-mit-instance-profile.md) mit `AmazonSSMManagedInstanceCore`. Sie muss auf Port 443 hinaus: Internet, NAT Gateway oder [Endpoints](../../vpc/vpc-endpoints-s3-und-ssm.md). Eingehend braucht sie **nichts**.
2. Security Group (Firewall) der Datenbank → Inbound: Port 5432 (PostgreSQL) oder 3306 (MySQL), Source = Security Group der Instanz.
3. RDS → Datenbank öffnen → Endpunkt (Adresse) kopieren.
4. Auf dem PC AWS CLI und **Session Manager Plugin** installieren.
5. Tunnel öffnen. Das geht nur per Befehl, weil er auf deinem PC endet. Instance ID und `DB-ENDPUNKT` ersetzen, Fenster offen lassen:

```bash
aws ssm start-session --region eu-central-1 --target i-0123456789abcdef0 \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["DB-ENDPUNKT"],"portNumber":["5432"],"localPortNumber":["15432"]}'
```

6. In einem zweiten Fenster verbinden:

```bash
psql "host=localhost port=15432 user=dbadmin dbname=webshop sslmode=require"
```

Bei MySQL: Port `3306` im Tunnel, danach ein MySQL-Programm auf `localhost`, Port `15432`.

</details>

## Prüfen
`select version();` antwortet. Bei der Datenbank steht «Öffentlich zugänglich: Nein».

## Wenn es nicht geht
- `TargetNotConnected` → Instanz ist nicht online: [Fehlersuche](../fehlersuche-instanz-erscheint-nicht.md).
- `SessionManagerPlugin is not found` → Plugin fehlt auf dem PC.
- Tunnel steht, Verbindung hängt → Security Group der Datenbank.

## Aufräumen
Tunnel mit Ctrl+C beenden. Instanz beenden (sie kostet laufend), dann die Regel aus der Security Group nehmen.
