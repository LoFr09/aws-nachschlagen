[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Secret in eine zweite Region replizieren

**Dienst:** Secrets Manager · **Stichwörter:** secrets manager, replikation, replica, replicate-secret-to-regions, zweite region, disaster recovery, remove-regions-from-replication, stop-replication-to-replica, promote

## Ziel
`demo/global` aus `eu-central-1` ist auch in `eu-west-1` lesbar und bleibt automatisch gleich.

## Voraussetzungen
Keine. Jedes Replikat kostet wie ein eigenes Secret.

## Schritte in der Konsole
1. Secrets Manager → Secret öffnen → Tab **Replication**.
2. **Replicate secret**.
3. AWS Region **Europe (Ireland)** wählen.
4. Encryption key lassen. Ein eigener Key muss in der Zielregion liegen.
5. **Replicate**.

## Schritte mit der CLI
```bash
# 1. Secret in Frankfurt
umask 077
aws secretsmanager get-random-password --region eu-central-1 \
  --query RandomPassword --output text | tr -d '\n' > wert.txt
aws secretsmanager create-secret --region eu-central-1 \
  --name demo/global --secret-string file://wert.txt

# 2. Replizieren
aws secretsmanager replicate-secret-to-regions --region eu-central-1 \
  --secret-id demo/global --add-replica-regions Region=eu-west-1

# 3. Wert ändern, nur in der Hauptregion möglich
aws secretsmanager get-random-password --region eu-central-1 \
  --query RandomPassword --output text | tr -d '\n' > wert.txt
aws secretsmanager put-secret-value --region eu-central-1 \
  --secret-id demo/global --secret-string file://wert.txt
rm -f wert.txt
```
Ausfall der Hauptregion: Replikat selbständig machen (in der Zielregion ausführen).
```bash
aws secretsmanager stop-replication-to-replica --region eu-west-1 --secret-id demo/global
```

## Prüfen, ob es geht
```bash
aws secretsmanager describe-secret --region eu-central-1 --secret-id demo/global \
  --query 'ReplicationStatus[].[Region,Status]' --output text
for R in eu-central-1 eu-west-1; do
  aws secretsmanager get-secret-value --region $R --secret-id demo/global \
    --query VersionId --output text
done
```
Erwartet: `eu-west-1 InSync` und zweimal dieselbe Version-ID. Bei `InProgress` kurz warten und wiederholen.

## Typische Fehler
- Status `Failed` → in der Zielregion gibt es schon ein Secret mit diesem Namen → `--force-overwrite-replica-secret` mitgeben.
- Ändern in der Zielregion geht nicht → Replikate sind nur lesbar → in der Hauptregion ändern.
- Anwendung findet das Secret nicht → ARN enthält die Region → ARN der Zielregion nehmen, auch in der IAM-Policy.

## Aufräumen
Zuerst das Replikat, dann das Original:
```bash
aws secretsmanager remove-regions-from-replication --region eu-central-1 \
  --secret-id demo/global --remove-replica-regions eu-west-1
aws secretsmanager delete-secret --region eu-central-1 \
  --secret-id demo/global --recovery-window-in-days 7
```
Hast du das Replikat selbständig gemacht, löschst du es stattdessen in `eu-west-1` mit `delete-secret`.

## Mehr dazu
- [AWS: Secrets replizieren](https://docs.aws.amazon.com/secretsmanager/latest/userguide/replicate-secrets.html)
- [AWS: Replikat selbständig machen](https://docs.aws.amazon.com/secretsmanager/latest/userguide/standalone-secret.html)
- [AWS: Fehler bei der Replikation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/replicate-secrets_troubleshoot.html)
