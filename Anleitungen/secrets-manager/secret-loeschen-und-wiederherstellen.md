[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Secret löschen und wiederherstellen

**Dienst:** Secrets Manager · **Stichwörter:** secrets manager, delete-secret, restore-secret, recovery window, scheduled for deletion, InvalidRequestException, name schon vergeben, force-delete-without-recovery, cancel deletion

## Ziel
Ein gelöschtes Secret liegt noch 7 bis 30 Tage im Papierkorb. So lange kannst du es zurückholen.

## Schritte in der Konsole
**Löschen**
1. Secrets Manager → Secret öffnen → **Actions** → **Delete secret**.
2. **Waiting period** `7` → **Schedule deletion**.

**Zurückholen**
1. **Secrets** → Zahnrad **Preferences**.
2. **Show secrets scheduled for deletion** einschalten → **Save**.
3. Secret öffnen → **Cancel deletion** → bestätigen.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | So geht es |
|---|---|
| «Frist 14 Tage» | **Waiting period** `14` |
| gleicher Name sofort wieder nötig | zurückholen und Wert ändern |
| sofort endgültig weg | nur per Befehl, siehe unten |
| Secret hat Kopien in anderen Regionen | zuerst [die Kopien löschen](secret-in-zweite-region-replizieren.md) |

Sofort löschen geht nur in CloudShell (Symbol `>_` oben). **Das lässt sich nicht rückgängig machen:**
```bash
aws secretsmanager delete-secret --secret-id demo/loeschen --force-delete-without-recovery
```

## Prüfen
Nach dem Zurückholen: Secret öffnen → **Retrieve secret value** zeigt den Wert.

## Typische Fehler
- Anwendung meldet `InvalidRequestException` → Secret ist im Papierkorb. Zurückholen.
- Name schon vergeben → das alte Secret wartet noch auf die Löschung.
- Löschen geht nicht → es gibt noch Kopien.

## Aufräumen
Nichts. Secrets im Papierkorb kosten nichts.

## Mehr dazu
[Secrets Manager einfach erklärt](einfach-erklaert.md) · [AWS: Secret löschen](https://docs.aws.amazon.com/secretsmanager/latest/userguide/manage_delete-secret.html) · [AWS: Secret wiederherstellen](https://docs.aws.amazon.com/secretsmanager/latest/userguide/manage_restore-secret.html)
