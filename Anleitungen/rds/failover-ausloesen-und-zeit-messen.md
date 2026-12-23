[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Multi-AZ-Failover auslösen und Ausfallzeit messen

**Dienst:** RDS · **Stichwörter:** rds, failover, multi-az, reboot with failover, force-failover, standby, ausfallzeit, downtime messen, events, multi-az instance failover completed, availability zone wechsel, endpoint

## Ziel
Einen Failover von der Primary- auf die Standby-Instanz auslösen und messen, wie lange die Datenbank nicht erreichbar war.

## Voraussetzungen
- Multi-AZ-DB `webshop-db` mit Status available, siehe [datenbank-multi-az-mit-secrets-manager.md](datenbank-multi-az-mit-secrets-manager.md). Ohne Multi-AZ lässt sich kein Failover erzwingen.
- Eine EC2-Instanz in derselben VPC, die auf den DB-Port darf, siehe [verbindung-von-ec2-testen.md](verbindung-von-ec2-testen.md).

## Schritte in der Konsole
1. Vorher notieren: RDS → Databases → `webshop-db` → Configuration bzw. Connectivity: aktuelle Availability Zone und Secondary Zone.
2. Auf der EC2-Instanz die Messschleife aus dem CLI-Teil (Schritt 2) starten.
3. RDS → Databases → `webshop-db` wählen → Actions → Reboot. Die Seite Reboot DB instance erscheint.
4. **Reboot with failover?** anhaken → Reboot. Voraussetzung: Status available.
5. Warten, bis die Schleife wieder «ok» zeigt. Dann abbrechen (Ctrl+C).
6. Bei der DB die Events ansehen (Reiter mit den Logs und Events der Instanz): «Multi-AZ instance failover started» und «Multi-AZ instance failover completed» mit Uhrzeit.

## Schritte mit der CLI
```bash
DB_ID=webshop-db
PORT=5432    # MySQL: 3306

# 1. Vorzustand festhalten (auf dem Laptop)
aws rds describe-db-instances --db-instance-identifier $DB_ID \
  --query 'DBInstances[0].[Endpoint.Address,AvailabilityZone,SecondaryAvailabilityZone,MultiAZ]' --output text

# 2. Messschleife auf der EC2-Instanz (Session Manager). HOST = Endpoint.Address von oben.
#    Prueft jede Sekunde, ob der DB-Port antwortet, und schreibt Zeit + Ergebnis.
HOST=webshop-db.xxxxxxxx.eu-central-1.rds.amazonaws.com
while true; do
  if timeout 2 bash -c "</dev/tcp/$HOST/$PORT" 2>/dev/null; then
    echo "$(date +%T) ok"
  else
    echo "$(date +%T) WEG"
  fi
  sleep 1
done | tee failover-messung.txt

# 3. Failover ausloesen (auf dem Laptop, zweites Fenster)
aws rds reboot-db-instance --db-instance-identifier $DB_ID --force-failover

# 4. Nachher: Events der letzten 60 Minuten
aws rds describe-events --source-type db-instance --source-identifier $DB_ID --duration 60 \
  --query 'Events[].[Date,Message]' --output text
```
Die Ausfallzeit ist die Spanne zwischen der ersten und der letzten «WEG»-Zeile in `failover-messung.txt`:
```bash
grep WEG failover-messung.txt | sed -n '1p;$p'
```
Der Portcheck misst, ob der Endpunkt TCP annimmt. Wenn die Aufgabe eine echte Abfrage verlangt, statt `/dev/tcp` den DB-Client mit `SELECT 1` in die Schleife setzen (siehe [verbindung-von-ec2-testen.md](verbindung-von-ec2-testen.md)).

## Prüfen, ob es geht
```bash
aws rds describe-events --source-type db-instance --source-identifier webshop-db --duration 60 \
  --query 'Events[].[Date,Message]' --output text | grep -i failover
# erwartet: "Multi-AZ instance failover started" und "Multi-AZ instance failover completed"

aws rds describe-db-instances --db-instance-identifier webshop-db \
  --query 'DBInstances[0].[DBInstanceStatus,AvailabilityZone,SecondaryAvailabilityZone]' --output text
# erwartet: "available", AZ und Secondary AZ gegenueber vorher vertauscht
```
Laut RDS-Doku dauert ein Failover typischerweise 60 bis 120 Sekunden. Der Endpunkt-Name bleibt gleich, RDS biegt den DNS-Eintrag auf die Standby-Instanz um. Die AZ-Anzeige kann nach dem Failover noch einige Minuten den alten Wert zeigen. Massgebend ist das Event «failover completed».

## Typische Fehler
- «Reboot with failover?» fehlt oder Fehlermeldung → DB ist nicht Multi-AZ oder nicht available (z. B. Backup oder Änderung läuft) → Multi-AZ einschalten bzw. warten, bis available.
- Daten fehlen nach dem Failover → laut Doku bricht der Failover die DB abrupt ab → vor dem Failover laufende Transaktionen stoppen.
- AZ hat sich nicht geändert → Anzeige hinkt nach → Events prüfen statt AZ.
- App bleibt nach dem Failover tot → sie hält alte Verbindungen oder hat die alte IP im DNS-Cache (z. B. Java-JVM ohne kurze DNS-TTL) → neu verbinden, DNS-TTL kurz halten.
- Schleife zeigt nie «ok» → DB-Port von der EC2 gar nicht erreichbar (SG) → zuerst [verbindung-von-ec2-testen.md](verbindung-von-ec2-testen.md).
- Zeit nicht belegt → Messung nur im Kopf → `tee` in eine Datei und Events als Beleg in die Notizen.

## Aufräumen
Nichts Zusätzliches. `failover-messung.txt` als Beleg behalten. DB löschen wie in [datenbank-multi-az-mit-secrets-manager.md](datenbank-multi-az-mit-secrets-manager.md).

## Passende Policys
- [../../Policy/rds/rds-start-stop.md](../../Policy/rds/rds-start-stop.md)
