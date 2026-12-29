[Startseite](../../README.md) · [RDS](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# RDS einfach erklärt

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
| Privat, nur für die App | [Netz und Firewall für die Datenbank vorbereiten](netz-und-firewall-fuer-die-datenbank-vorbereiten.md) |
| Muss bei Ausfall weiterlaufen | [Ausfallsichere Datenbank erstellen (Multi-AZ)](ausfallsichere-datenbank-erstellen-multi-az.md) |
| Viele Lesezugriffe, Berichte bremsen | [Datenbank mit einer Kopie entlasten](aufgaben/datenbank-mit-einer-kopie-entlasten.md) |
| Aurora, Writer und Reader | [Aurora-Datenbank erstellen](aurora-datenbank-erstellen.md) |
| Stand von gestern 14 Uhr zurückholen | [Datenbank auf eine frühere Uhrzeit zurücksetzen](datenbank-auf-eine-fruehere-uhrzeit-zuruecksetzen.md) |
| Sichern vor einer Änderung | [Datenbank von Hand sichern (Snapshot)](datenbank-von-hand-sichern-snapshot.md) |
| Zu klein, Speicher voll | [Datenbank grösser machen](datenbank-groesser-machen.md) |
| Lambda, zu viele Verbindungen | [Zu viele Verbindungen: RDS Proxy davor](zu-viele-verbindungen-rds-proxy-davor.md) |
| Daten verschlüsselt speichern | [Bestehende Datenbank verschlüsseln](bestehende-datenbank-verschluesseln.md) |
| Verbindung verschlüsseln | [Nur verschlüsselte Verbindungen erlauben (TLS)](nur-verschluesselte-verbindungen-erlauben-tls.md) |
| Anmelden ohne Passwort | [Ohne Passwort an der Datenbank anmelden (IAM)](ohne-passwort-an-der-datenbank-anmelden-iam.md) |
| Einstellung ändern | [Einstellungen der Datenbank ändern (Parameter Group)](einstellungen-der-datenbank-aendern-parameter-group.md) |
| Keine Tabellen, nur Schlüssel und Wert | [DynamoDB](../dynamodb/einfach-erklaert.md) |

## Neue Aufgabe? So gehst du vor
1. Welche Engine, welcher Port? PostgreSQL 5432, MySQL 3306.
2. Zuerst Netz: Subnet Group und Security Group.
3. Datenbank früh anlegen, es dauert Minuten. Verschlüsselung geht nur jetzt.

## Prüfen
Status **Available**, dann [verbinden](vom-server-auf-die-datenbank-verbinden.md).

## Typische Fehler
- Keine Verbindung → fast immer die Security Group.
- Änderung wirkt nicht → **Apply immediately** vergessen, oder Neustart fehlt.
- Gestoppte Datenbank läuft wieder → AWS startet sie nach 7 Tagen.

---

**Dienst:** RDS · **Stichwörter:** rds, datenbank, einfach erklärt, überblick, multi-az oder read replica, aurora, snapshot, backup, welche datenbank, unbekannte aufgabe
