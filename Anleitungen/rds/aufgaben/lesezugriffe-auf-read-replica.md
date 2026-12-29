[Startseite](../../../README.md) · [RDS](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Datenbank entlasten mit einer Read Replica

**Dienst:** RDS · **Stichwörter:** read replica, lesereplikat, leselast, nur lesen, replikation, multi-az unterschied, backup retention, replica lag, promote

## Aufgabe
Berichte bremsen die produktive Datenbank `webshop-db`. Sie sollen auf einer Kopie laufen. Die Kopie wird laufend nachgeführt und erlaubt nur Lesen.

## Lösung
<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

**Multi-AZ** ist für Ausfälle. **Read Replica** ist für mehr Lesen und hat eine eigene Adresse (Endpoint).

1. RDS → `webshop-db` → **Modify** → **Backup retention period** mindestens `1`.
2. Liegt das Passwort bei RDS im Secrets Manager? Dann geht keine Replica (ausser SQL Server und Db2). Im selben Fenster **Manage master credentials in AWS Secrets Manager** abwählen und ein neues Passwort setzen. RDS löscht sein altes Secret, die App braucht das neue Passwort.
3. **Continue** → **Apply immediately** → **Modify DB instance**. Warten auf **Available**.
4. `webshop-db` → **Actions** → **Create read replica**.
5. Name `webshop-db-lesen`, gleiche Klasse, **Public access** **No**, `db-sg` → **Create read replica**.
6. Warten auf **Available**. Die Berichte auf den Endpoint der Replica umstellen.

Das neue Passwort gehört in ein [eigenes Secret](../../secrets-manager/secret-anlegen-und-lesen.md), nicht in den Code.

</details>

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Kopie in einer anderen Region | **AWS Region** in Schritt 5 |
| Kopie soll selbständig werden | Replica → **Actions** → **Promote** |
| Aurora | **Add reader** statt Read Replica |

## Prüfen
[An der Replica anmelden](../verbindung-von-ec2-testen.md): `SELECT` geht, `INSERT` wird abgelehnt.

## Wenn es nicht geht
- Replica lässt sich nicht anlegen → Backups sind aus, oder RDS verwaltet das Passwort noch.
- Neue Daten fehlen → kurz warten, Metrik `ReplicaLag` ansehen.

## Aufräumen
Zuerst die Replica löschen, dann `webshop-db`. Beide kosten pro Stunde. Bleibt `webshop-db`, dort wieder **Manage master credentials in AWS Secrets Manager** einschalten und das eigene Secret löschen.

## Mehr dazu
[RDS einfach erklärt](../einfach-erklaert.md) · [AWS: Einschränkungen Secrets Manager](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-secrets-manager.html) · [AWS: Read Replica erstellen](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.Create.html)
