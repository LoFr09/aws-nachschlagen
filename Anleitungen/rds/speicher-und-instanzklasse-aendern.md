[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Speicher vergrössern und Instanzklasse ändern

**Dienst:** RDS · **Stichwörter:** rds, scale up, instance class, instanzklasse, grösser machen, speicher vergrössern, allocated storage, storage autoscaling, max-allocated-storage, gp3, storage-optimization, storage-full, PendingModifiedValues

## Ziel
`webshop-db` bekommt mehr Speicher, wächst bei Bedarf selbst weiter und läuft auf einer grösseren Klasse.

## Voraussetzungen
- DB `webshop-db` ist **Available**: [datenbank-multi-az-mit-secrets-manager.md](datenbank-multi-az-mit-secrets-manager.md).
- Klasse ändern heisst Ausfall. Speicher vergrössern nicht.
- Speicher lässt sich **nie** verkleinern. Grössere Klasse und mehr Speicher kosten laufend mehr.

## Schritte in der Konsole
1. RDS → **Databases** → `webshop-db` → **Modify**.
2. **DB instance class** wählen.
3. **Allocated storage**: neuer Wert, mindestens 10 % mehr.
4. **Storage autoscaling** einschalten, **Maximum storage threshold** eintragen.
5. **Continue** → **Apply immediately** → **Modify DB instance**.

## Schritte mit der CLI
```bash
DB_ID=webshop-db
KLASSE=db.t3.small

# 1. Ist-Zustand
aws rds describe-db-instances --db-instance-identifier $DB_ID \
  --query 'DBInstances[0].[DBInstanceClass,AllocatedStorage,MaxAllocatedStorage,StorageType]' --output text

# 2. Gibt es die Klasse für diese Version?
read ENGINE VERSION <<< $(aws rds describe-db-instances --db-instance-identifier $DB_ID \
  --query 'DBInstances[0].[Engine,EngineVersion]' --output text)
aws rds describe-orderable-db-instance-options --engine $ENGINE --engine-version $VERSION \
  --db-instance-class $KLASSE \
  --query 'OrderableDBInstanceOptions[].[DBInstanceClass,StorageType,MultiAZCapable]' --output table

# 3. Speicher auf 30 GiB, Autoscaling bis 100 GiB, neue Klasse (Ausfall)
aws rds modify-db-instance --db-instance-identifier $DB_ID \
  --allocated-storage 30 --max-allocated-storage 100 \
  --db-instance-class $KLASSE --apply-immediately
```
Ohne `--apply-immediately` passiert die Änderung erst im nächsten Wartungsfenster.

## Prüfen, ob es geht
```bash
aws rds describe-db-instances --db-instance-identifier $DB_ID \
  --query 'DBInstances[0].[DBInstanceStatus,DBInstanceClass,AllocatedStorage,MaxAllocatedStorage,PendingModifiedValues]'
# erwartet am Ende: available, db.t3.small, 30, 100, {}
```
Der Status wechselt über `modifying` und kann danach `storage-optimization` zeigen. Die DB ist dabei benutzbar.

## Typische Fehler
- Nichts passiert → Änderung steht in `PendingModifiedValues`, mit `--apply-immediately` wiederholen.
- Zweite Speicheränderung abgelehnt → Optimierung läuft noch, oder schon 4 Änderungen in 24 Stunden.
- `Invalid max storage size` → Maximum muss mindestens 10 % über dem aktuellen Speicher liegen.
- Klasse abgelehnt → für Engine-Version oder Multi-AZ nicht verfügbar, Schritt 2.

## Aufräumen
```bash
# Kleinere Klasse zurück (wieder Ausfall). Der Speicher bleibt gross.
aws rds modify-db-instance --db-instance-identifier $DB_ID \
  --db-instance-class db.t3.micro --apply-immediately
```

## Mehr dazu
- [AWS: DB-Instanz ändern](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.DBInstance.Modifying.html)
- [AWS: Storage Autoscaling](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIOPS.Autoscaling.html)
- [AWS: Was welche Einstellung auslöst](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ModifyInstance.Settings.html)
