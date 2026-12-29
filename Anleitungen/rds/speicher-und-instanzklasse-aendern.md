[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Speicher vergrössern und Instanzklasse ändern

**Dienst:** RDS · **Stichwörter:** rds, scale up, instance class, instanzklasse, grösser machen, speicher vergrössern, allocated storage, storage autoscaling, max-allocated-storage, gp3, storage-optimization, storage-full, PendingModifiedValues

## Ziel
Die Datenbank ist zu langsam oder fast voll. Du gibst ihr mehr Leistung (Klasse) oder mehr Speicher.

## Voraussetzungen
[Datenbank](datenbank-multi-az-mit-secrets-manager.md) mit Status **Available**.

**Achtung:** Klasse ändern heisst kurzer Ausfall. Speicher lässt sich **nie** verkleinern. Beides kostet laufend mehr.

## Schritte in der Konsole
1. RDS → **Databases** → `webshop-db` → **Modify**.
2. **DB instance class**: grössere Klasse, z. B. `db.t3.small`.
3. **Allocated storage**: neuer Wert, mindestens 10 % mehr, z. B. `30`.
4. **Storage autoscaling** an, **Maximum storage threshold** `100`. So wächst der Speicher selbst.
5. **Continue** → **Apply immediately** → **Modify DB instance**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| ohne Ausfall am Tag | **Apply during the next scheduled maintenance window** |
| nur Speicher | Schritt 2 auslassen, kein Ausfall |
| nur Lesen ist langsam | [Read Replica](aufgaben/lesezugriffe-auf-read-replica.md) |
| zu viele Verbindungen | [RDS Proxy](rds-proxy-vor-lambda.md) |

## Prüfen
Datenbank → **Configuration**: neue Klasse und neuer Speicher. Der Status kann `storage-optimization` zeigen, die Datenbank läuft dabei.

## Typische Fehler
- Nichts passiert → die Änderung wartet auf das Wartungsfenster. Nochmals mit **Apply immediately**.
- Zweite Speicheränderung abgelehnt → Optimierung läuft noch, oder schon 4 Änderungen in 24 Stunden.
- `Invalid max storage size` → Maximum mindestens 10 % über dem jetzigen Speicher.
- Klasse abgelehnt → für diese Version nicht verfügbar, andere wählen.

## Aufräumen
Wieder die kleine Klasse wählen (nochmals Ausfall). Der grosse Speicher bleibt und kostet.

## Mehr dazu
[RDS einfach erklärt](einfach-erklaert.md) · [AWS: Instanz ändern](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.DBInstance.Modifying.html) · [AWS: Storage Autoscaling](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIOPS.Autoscaling.html) · [AWS: Was löst einen Ausfall aus](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ModifyInstance.Settings.html)
