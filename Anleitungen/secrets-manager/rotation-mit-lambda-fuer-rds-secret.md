[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Rotation für ein selbst angelegtes RDS-Secret mit Lambda einrichten

**Dienst:** Secrets Manager · **Stichwörter:** rotation, secret rotieren, rotation function, lambda rotation, edit rotation, automatic rotation, single user, alternating users, rotate-secret, rotation-lambda-arn, rds secret, schedule expression, rotation fehlgeschlagen

## Ziel

Ein Secret mit DB-Zugangsdaten, das du selbst angelegt hast (nicht von RDS verwaltet), automatisch rotieren lassen. Secrets Manager legt dazu eine Lambda-Funktion an, die das Passwort in der DB und im Secret ändert.

Wenn RDS das Masterpasswort selbst verwalten darf, ist das einfacher und braucht keine Lambda: [rds-masterpasswort-von-secrets-manager-verwalten.md](rds-masterpasswort-von-secrets-manager-verwalten.md).

## Voraussetzungen

- Die RDS-DB läuft.
- Ein Secret mit den DB-Zugangsdaten existiert. In der Konsole beim Anlegen den Secret type für Datenbank-Zugangsdaten wählen, dann die DB auswählen und Benutzer und Passwort eintragen ([secret-anlegen-und-lesen.md](secret-anlegen-und-lesen.md)). Per CLI muss das JSON die Felder haben, die die Rotation erwartet, z. B. `engine`, `host`, `username`, `password`, `dbname`, `port`.
- Du darfst IAM-Rollen anlegen und Policys anhängen (`iam:CreateRole`, `iam:AttachRolePolicy`). Die Konsole baut die Rolle der Rotations-Lambda selbst.

## Schritte in der Konsole

1. Secrets Manager öffnen, das Secret anklicken.
2. Im Abschnitt **Rotation configuration** **Edit rotation**.
3. **Automatic rotation** einschalten.
4. **Rotation schedule**: im **Schedule expression builder** z. B. alle 30 Tage, oder als **Schedule expression** `rate(30 days)`. Zeiten sind UTC.
5. Optional **Window duration**, z. B. `3h`.
6. **Rotate immediately when the secret is stored** angekreuzt lassen, wenn sofort getestet werden soll.
7. **Rotation function**: **Create a new Lambda function** und einen Namen eingeben (Secrets Manager setzt `SecretsManager` davor). Oder eine bestehende wählen.
8. **Rotation strategy**: **Single user** (der Benutzer ändert sein eigenes Passwort). **Alternating users** braucht zusätzlich ein Secret mit Superuser-Zugang.
9. **Save**.
10. Netzwerk prüfen (siehe unten). Ohne das schlägt die Rotation fehl.

## Netzwerk für die Rotations-Lambda

Die Lambda muss zwei Dinge erreichen:

- **die DB**: Lambda im selben VPC wie die DB. Die Security Group der Lambda erlaubt ausgehend den DB-Port, die Security Group der DB erlaubt eingehend von der Lambda-Security-Group.
- **den Secrets-Manager-Endpunkt**: in einem VPC ohne Internet einen Interface VPC Endpoint für `secretsmanager` anlegen (AWS empfiehlt das), sonst NAT Gateway ([../vpc/vpc-endpoints-s3-und-ssm.md](../vpc/vpc-endpoints-s3-und-ssm.md), [../vpc/nat-gateway-fuer-private-subnetze.md](../vpc/nat-gateway-fuer-private-subnetze.md)).

## Schritte mit der CLI

Die CLI legt die Rotations-Lambda nicht selbst an. Wenn die Funktion schon existiert (z. B. aus der Konsole für ein anderes Secret), kannst du sie per CLI zuweisen:

```bash
SECRET_ID=firma/bestellungen/db
ROT_LAMBDA_ARN=arn:aws:lambda:eu-central-1:111122223333:function:SecretsManagerbestellungen-rotation

# Rotation einschalten: Funktion + Plan, startet sofort eine erste Rotation
aws secretsmanager rotate-secret \
  --secret-id "$SECRET_ID" \
  --rotation-lambda-arn "$ROT_LAMBDA_ARN" \
  --rotation-rules '{"ScheduleExpression": "rate(30 days)", "Duration": "3h"}'

# Spaeter von Hand eine Rotation ausloesen (nimmt die gespeicherte Konfiguration)
aws secretsmanager rotate-secret --secret-id "$SECRET_ID"

# Rotation wieder ausschalten
# aws secretsmanager cancel-rotate-secret --secret-id "$SECRET_ID"
```

Laut CLI-Hilfe: Wer `rotate-secret` aufruft, braucht zusätzlich `lambda:InvokeFunction` auf die Rotationsfunktion.

## Prüfen, ob es geht

```bash
aws secretsmanager describe-secret --secret-id "$SECRET_ID" \
  --query '[RotationEnabled,RotationLambdaARN,RotationRules,LastRotatedDate]'
# erwartet: true, ARN der Funktion, der Plan, ein aktuelles Datum nach der ersten Rotation

# Versionen: nach erfolgreicher Rotation hat eine neue Version AWSCURRENT, die alte AWSPREVIOUS
aws secretsmanager list-secret-version-ids --secret-id "$SECRET_ID"
```

Schlägt die Rotation fehl: CloudWatch Logs der Rotations-Lambda lesen (Log Group `/aws/lambda/<funktionsname>`).

## Typische Fehler

- Rotation scheitert, im Lambda-Log hängt der Aufruf an Secrets Manager → Lambda erreicht den Endpunkt nicht → VPC Endpoint `secretsmanager` oder NAT fehlt.
- Rotation scheitert bei der Verbindung zur DB → Security Groups lassen Lambda → DB nicht zu → Regel auf dem DB-Port mit der Lambda-SG als Quelle.
- Rotation scheitert mit Hinweis auf Felder im Secret → das Secret-JSON hat nicht die erwarteten Schlüssel (`engine`, `host`, `username`, `password` ...) → Secret in der Konsole als Datenbank-Secret anlegen.
- Erneutes `rotate-secret` gibt einen Fehler, weil noch eine Rotation läuft → laut CLI-Hilfe bleibt nach einem Fehlschlag die Markierung `AWSPENDING` hängen → Fehler im Lambda-Log beheben.
- Alternating users gewählt ohne Superuser-Secret → Strategie **Single user** nehmen, wenn die Aufgabe nichts anderes verlangt.

## Aufräumen

```bash
aws secretsmanager cancel-rotate-secret --secret-id "$SECRET_ID"
aws secretsmanager delete-secret --secret-id "$SECRET_ID" --recovery-window-in-days 7
# Rotations-Lambda und ihre Rolle loeschen, wenn sie kein anderes Secret mehr braucht
aws lambda delete-function --function-name SecretsManagerbestellungen-rotation
```

Danach VPC Endpoint und Security-Group-Regeln entfernen, wenn sie nur für die Rotation angelegt wurden.

## Passende Policys

- [../../Policy/lambda/lambda-secret-rotation.md](../../Policy/lambda/lambda-secret-rotation.md)
- [../../Policy/lambda/lambda-vpc.md](../../Policy/lambda/lambda-vpc.md)
- [../../Policy/secrets-ssm-kms/secret-lesen.md](../../Policy/secrets-ssm-kms/secret-lesen.md)
- [../../Policy/secrets-ssm-kms/kms-key-nutzen.md](../../Policy/secrets-ssm-kms/kms-key-nutzen.md)
- [../../Policy/vpc/interface-endpoint-policy.md](../../Policy/vpc/interface-endpoint-policy.md)
