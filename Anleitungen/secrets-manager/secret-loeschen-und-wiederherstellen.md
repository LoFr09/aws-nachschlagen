[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Secret löschen und wiederherstellen

**Dienst:** Secrets Manager · **Stichwörter:** secrets manager, delete-secret, restore-secret, recovery window, scheduled for deletion, InvalidRequestException, name schon vergeben, force-delete-without-recovery, cancel deletion

## Ziel
Ein Secret mit Wartefrist löschen, zurückholen oder sofort endgültig löschen.

## Voraussetzungen
Keine. Frist: 7 bis 30 Tage. Bei bestehendem Secret Schritt 1 weglassen und den Namen anpassen.

## Schritte in der Konsole
**Löschen**
1. Secret öffnen → **Actions** → **Delete secret**.
2. **Waiting period** `7` → **Schedule deletion**.

**Wiederherstellen**
1. Secrets Manager → **Secrets** → Zahnrad **Preferences**.
2. **Show secrets scheduled for deletion** einschalten → **Save**.
3. Secret öffnen → **Cancel deletion** → bestätigen.

## Schritte mit der CLI
```bash
# 1. Secret anlegen
umask 077
aws secretsmanager get-random-password --query RandomPassword --output text | tr -d '\n' > wert.txt
aws secretsmanager create-secret --name demo/loeschen --secret-string file://wert.txt
rm -f wert.txt

# 2. Löschen mit Frist
aws secretsmanager delete-secret --secret-id demo/loeschen --recovery-window-in-days 7

# 3. Zum Löschen vorgemerkte Secrets anzeigen
aws secretsmanager list-secrets --include-planned-deletion \
  --query 'SecretList[?DeletedDate].[Name,DeletedDate]' --output table

# 4. Wiederherstellen
aws secretsmanager restore-secret --secret-id demo/loeschen
```

## Prüfen, ob es geht
```bash
aws secretsmanager describe-secret --secret-id demo/loeschen --query DeletedDate
aws secretsmanager get-secret-value --secret-id demo/loeschen --query Name
```
Erwartet: `null`, dann `"demo/loeschen"`.

## Typische Fehler
- Lesen meldet `InvalidRequestException` → Secret ist zum Löschen vorgemerkt → Schritt 4.
- Neues Secret mit gleichem Namen geht nicht → das alte wartet noch auf die Löschung → wiederherstellen oder sofort löschen.
- Löschen scheitert → es gibt noch Replikate → zuerst [diese entfernen](secret-in-zweite-region-replizieren.md).

## Aufräumen
Sofort und endgültig, nicht rückgängig zu machen:
```bash
aws secretsmanager delete-secret --secret-id demo/loeschen --force-delete-without-recovery
```

## Mehr dazu
- [AWS: Secret löschen](https://docs.aws.amazon.com/secretsmanager/latest/userguide/manage_delete-secret.html)
- [AWS: Secret wiederherstellen](https://docs.aws.amazon.com/secretsmanager/latest/userguide/manage_restore-secret.html)
- [Secret anlegen und lesen](secret-anlegen-und-lesen.md)
