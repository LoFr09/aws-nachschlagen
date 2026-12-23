[Startseite](../../README.md) · [EC2](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Instanz gegen Löschen und Stoppen schützen

**Dienst:** EC2 · **Stichwörter:** termination protection, stop protection, löschschutz, stoppschutz, disableApiTermination, disableApiStop, instanz lässt sich nicht löschen

## Ziel
Die Instanz `web-1` lässt sich nicht mehr aus Versehen beenden oder stoppen.

## Voraussetzungen
- Eine Instanz mit Name-Tag `web-1`: [webserver-mit-user-data-und-imdsv2.md](webserver-mit-user-data-und-imdsv2.md)
- Keine Spot-Instanz, dort geht der Schutz nicht.

## Schritte in der Konsole
1. EC2 → **Instances** → `web-1` markieren.
2. **Actions** → **Instance settings** → **Change termination protection** → **Enable** → **Save**.
3. **Actions** → **Instance settings** → **Change stop protection** → **Enable** → **Save**.

Beim Start einer neuen Instanz: **Advanced details** → **Termination protection** und **Stop protection** auf **Enable**.

## Schritte mit der CLI
```bash
INSTANCE_ID=$(aws ec2 describe-instances \
  --filters Name=tag:Name,Values=web-1 Name=instance-state-name,Values=running,stopped \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)

# Schutz gegen Beenden
aws ec2 modify-instance-attribute --instance-id "$INSTANCE_ID" --disable-api-termination

# Schutz gegen Stoppen (pro Aufruf nur ein Attribut)
aws ec2 modify-instance-attribute --instance-id "$INSTANCE_ID" --disable-api-stop
```
Bei `aws ec2 run-instances` heissen die Optionen gleich: `--disable-api-termination --disable-api-stop`.

## Prüfen, ob es geht
```bash
aws ec2 describe-instance-attribute --instance-id "$INSTANCE_ID" \
  --attribute disableApiTermination --query DisableApiTermination.Value
aws ec2 describe-instance-attribute --instance-id "$INSTANCE_ID" \
  --attribute disableApiStop --query DisableApiStop.Value
```
Erwartet: zweimal `true`. Erst dann testen:
```bash
aws ec2 stop-instances --instance-ids "$INSTANCE_ID"
```
Erwartet: eine Fehlermeldung, die Instanz läuft weiter.

## Typische Fehler
- Stack- oder VPC-Löschung bleibt hängen → Schutz zuerst ausschalten.
- Auto Scaling beendet die Instanz trotzdem → dort [Instanz-Schutz](../auto-scaling/instanz-schutz-und-standby.md) einschalten.
- `shutdown` im Betriebssystem stoppt die Instanz trotzdem → davor schützt die Einstellung nicht.

## Aufräumen
```bash
aws ec2 modify-instance-attribute --instance-id "$INSTANCE_ID" --no-disable-api-stop
aws ec2 modify-instance-attribute --instance-id "$INSTANCE_ID" --no-disable-api-termination
# Nur wenn du die Instanz nicht mehr brauchst (sie kostet, solange sie läuft)
aws ec2 terminate-instances --instance-ids "$INSTANCE_ID"
```

## Mehr dazu
- [AWS: Termination Protection](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Using_ChangingDisableAPITermination.html)
- [AWS: Stop Protection](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-stop-protection.html)
