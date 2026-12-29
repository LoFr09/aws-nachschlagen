[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Multi-AZ-Failover auslösen und Ausfallzeit messen

**Dienst:** RDS · **Stichwörter:** rds, failover, multi-az, reboot with failover, force-failover, standby, ausfallzeit, downtime messen, events, multi-az instance failover completed, availability zone wechsel, endpoint

## Ziel
Failover heisst: Die Ersatz-Datenbank übernimmt. Du löst das von Hand aus und misst, wie lange die Datenbank weg ist.

## Voraussetzungen
- [Multi-AZ-Datenbank](datenbank-multi-az-mit-secrets-manager.md), Status **Available**.
- [EC2-Instanz, die sie erreicht](verbindung-von-ec2-testen.md).

## Schritte in der Konsole
1. RDS → `webshop-db`: Endpoint und beide Zonen aufschreiben.
2. EC2 → Instanz → **Connect** → **Session Manager** → **Connect**.
3. Messung starten, `HOST` durch deinen Endpoint ersetzen:
```bash
HOST=webshop-db.xxxxxxxx.eu-central-1.rds.amazonaws.com
PORT=5432    # MySQL: 3306
while true; do
  if timeout 2 bash -c "</dev/tcp/$HOST/$PORT" 2>/dev/null; then S=ok; else S=WEG; fi
  echo "$(date +%T) $S"; sleep 1
done | tee ~/messung.txt
```
4. RDS → `webshop-db` → **Actions** → **Reboot**.
5. **Reboot with failover?** ankreuzen → **Reboot**.
6. Warten, bis wieder `ok` kommt. Mit Ctrl+C stoppen.
7. Ausfallzeit = erste bis letzte Zeile mit `WEG`.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Aurora | Instanz im Cluster wählen → **Actions** → **Failover** |
| nur neu starten | Schritt 5 ohne Häkchen |
| Mail bei Failover | RDS → **Event subscriptions** mit SNS |

## Prüfen
Events der Datenbank ansehen: «Multi-AZ instance failover started» und «completed». Normal sind 60 bis 120 Sekunden. Der Endpoint bleibt gleich.

## Typische Fehler
- Häkchen fehlt → Datenbank ist nicht Multi-AZ oder nicht **Available**.
- Zone sieht unverändert aus → Anzeige ist langsam, die Events zählen.
- App bleibt tot → sie hält alte Verbindungen, App neu starten.
- Nie `ok` → Security Group sperrt den Port.

## Aufräumen
Die Messdatei als Beleg behalten. Datenbank und EC2-Instanz löschen, wenn du sie nicht mehr brauchst. Beide kosten laufend.

## Mehr dazu
[RDS einfach erklärt](einfach-erklaert.md) · [Aurora-Cluster](aurora-cluster-anlegen.md) · [AWS: Neustart mit Failover](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_RebootInstance.html)
