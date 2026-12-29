[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler)

# RDS einfach erklärt

**Dienst:** RDS · **Stichwörter:** rds, datenbank, einfach erklärt, überblick, multi-az oder read replica, aurora, snapshot, backup, welche datenbank, unbekannte aufgabe

## Ziel
RDS ist eine Mietwohnung für deine Datenbank. AWS macht die Reparaturen, du nur die Tabellen.

## Wörter
| Wort | Heisst |
|---|---|
| Engine | Art, z. B. PostgreSQL oder MySQL |
| Endpoint | Adresse der Datenbank |
| Subnet Group | erlaubte Subnetze |
| Multi-AZ | Ersatz in einem zweiten Rechenzentrum |
| Read Replica | Kopie nur zum Lesen |
| Snapshot | Foto der Datenbank |

## Was nehme ich?
| In der Aufgabe steht | Nimm |
|---|---|
| Privat, nur für die App | [Subnet Group, Security Group](db-subnet-group-und-security-group.md) |
| Muss bei Ausfall weiterlaufen | [Multi-AZ](datenbank-multi-az-mit-secrets-manager.md) |
| Viele Lesezugriffe, Berichte bremsen | [Read Replica](aufgaben/lesezugriffe-auf-read-replica.md) |
| Aurora, Writer und Reader | [Aurora-Cluster](aurora-cluster-anlegen.md) |
| Stand von gestern 14 Uhr zurückholen | [Point-in-Time](automatische-backups-und-point-in-time-restore.md) |
| Sichern vor einer Änderung | [Snapshot](snapshot-und-restore.md) |
| Zu klein, Speicher voll | [Klasse und Speicher](speicher-und-instanzklasse-aendern.md) |
| Lambda, zu viele Verbindungen | [RDS Proxy](rds-proxy-vor-lambda.md) |
| Daten verschlüsselt speichern | [Verschlüsselung](verschluesselung-nachtraeglich-einschalten.md) |
| Verbindung verschlüsseln | [TLS](verbindung-nur-mit-tls.md) |
| Anmelden ohne Passwort | [IAM](iam-authentifizierung-verwenden.md) |
| Einstellung ändern | [Parameter Group](parameter-group-anpassen.md) |
| Keine Tabellen, nur Schlüssel und Wert | [DynamoDB](../dynamodb/einfach-erklaert.md) |

## Neue Aufgabe? So gehst du vor
1. Welche Engine, welcher Port? PostgreSQL 5432, MySQL 3306.
2. Zuerst Netz: Subnet Group und Security Group.
3. Datenbank früh anlegen, es dauert Minuten. Verschlüsselung geht nur jetzt.

## Prüfen
Status **Available**, dann [verbinden](verbindung-von-ec2-testen.md).

## Typische Fehler
- Keine Verbindung → fast immer die Security Group.
- Änderung wirkt nicht → **Apply immediately** vergessen, oder Neustart fehlt.
- Gestoppte Datenbank läuft wieder → AWS startet sie nach 7 Tagen.
