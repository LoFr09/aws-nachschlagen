[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Parameter Group anlegen und Werte ändern

**Dienst:** RDS · **Stichwörter:** rds, parameter group, db parameter group, datenbank einstellung, max_connections, log_min_duration_statement, statisch, dynamisch, static, dynamic, pending-reboot, neustart, family, modify-db-parameter-group

## Ziel
Eine Parameter Group ist die Liste mit den Einstellungen der Datenbank. Die Standardliste kannst du nicht ändern, darum legst du eine eigene an.

## Voraussetzungen
[Datenbank](datenbank-multi-az-mit-secrets-manager.md) mit Status **Available**. Der Neustart unterbricht sie kurz.

## Schritte in der Konsole
1. RDS → `webshop-db` → **Configuration**: Engine-Version merken.
2. **Parameter groups** → **Create parameter group**.
3. Name `webshop-params`, Beschreibung, **Engine type** und **Parameter group family** passend zur Version → **Create**.
4. Gruppe öffnen → **Edit** → Parameter suchen, Wert ändern → **Save changes**.
5. **Databases** → `webshop-db` → **Modify** → **DB parameter group** `webshop-params`.
6. **Continue** → **Apply immediately** → **Modify DB instance**.
7. Wenn **Available**: **Actions** → **Reboot**. Ohne Neustart gilt die neue Gruppe nicht.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| höchstens 100 Verbindungen | `max_connections` = `100` |
| Abfragen über 1 Sekunde ins Log | PostgreSQL: `log_min_duration_statement` = `1000` |
| nur verschlüsselte Verbindungen | [TLS erzwingen](verbindung-nur-mit-tls.md) |
| Aurora, für den ganzen Cluster | **DB Cluster Parameter Group** anlegen |

## Prüfen
Datenbank → **Configuration**: `webshop-params` mit Status **in-sync**. In der Datenbank zeigt `SHOW max_connections;` den Wert `100`.

## Typische Fehler
- Status **pending-reboot** → neu starten. Statische Parameter gelten immer erst danach.
- Gruppe nicht wählbar → Family passt nicht zur Version der Datenbank.
- Werte nicht änderbar → du bist in der Default-Gruppe.

## Aufräumen
Bei der Datenbank wieder die Default-Gruppe wählen, neu starten, dann `webshop-params` löschen. Die Gruppe kostet nichts.

## Mehr dazu
[RDS einfach erklärt](einfach-erklaert.md) · [Logs nach CloudWatch](logs-nach-cloudwatch-exportieren.md) · [AWS: Parameter ändern](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithParamGroups.Modifying.html) · [AWS: Gruppe anhängen](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithParamGroups.Associating.html)
