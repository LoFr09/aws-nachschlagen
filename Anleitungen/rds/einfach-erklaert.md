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
| Privat, nur für die App | [Netz vorbereiten](netz-vorbereiten.md) |
| Muss bei Ausfall weiterlaufen | [Multi AZ](multi-az.md) |
| Viele Lesezugriffe, Berichte bremsen | [Lesekopie](aufgaben/lesekopie.md) |
| Aurora, Writer und Reader | [Aurora](aurora.md) |
| Stand von gestern 14 Uhr zurückholen | [Zurücksetzen](zuruecksetzen.md) |
| Sichern vor einer Änderung | [Snapshot](snapshot.md) |
| Zu klein, Speicher voll | [Datenbank vergrössern](datenbank-vergroessern.md) |
| Lambda, zu viele Verbindungen | [RDS Proxy](rds-proxy.md) |
| Daten verschlüsselt speichern | [Nachträglich verschlüsseln](nachtraeglich-verschluesseln.md) |
| Verbindung verschlüsseln | [TLS erzwingen](tls-erzwingen.md) |
| Anmelden ohne Passwort | [IAM Anmeldung](iam-anmeldung.md) |
| Einstellung ändern | [Parameter Group](parameter-group.md) |
| Keine Tabellen, nur Schlüssel und Wert | [DynamoDB](../dynamodb/einfach-erklaert.md) |

## Neue Aufgabe? So gehst du vor
1. Welche Engine, welcher Port? PostgreSQL 5432, MySQL 3306.
2. Zuerst Netz: Subnet Group und Security Group.
3. Datenbank früh anlegen, es dauert Minuten. Verschlüsselung geht nur jetzt.

## Prüfen
Status **Available**, dann [verbinden](verbinden.md).

## Typische Fehler
- Keine Verbindung → fast immer die Security Group.
- Änderung wirkt nicht → **Apply immediately** vergessen, oder Neustart fehlt.
- Gestoppte Datenbank läuft wieder → AWS startet sie nach 7 Tagen.

---

**Dienst:** RDS · **Stichwörter:** rds, datenbank, einfach erklärt, überblick, multi-az oder read replica, aurora, snapshot, backup, welche datenbank, unbekannte aufgabe
