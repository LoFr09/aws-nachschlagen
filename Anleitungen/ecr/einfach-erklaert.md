[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# ECR einfach erklärt

## Ziel
ECR ist wie ein Lagerhaus für fertig gepackte Programme (Images). Du legst sie hinein, ECS oder Lambda holt sie ab.

## Wörter
| Wort | Heisst |
|---|---|
| Repository | Regal für ein Programm |
| Tag | Etikett, zum Beispiel `v1` |
| Digest | Fingerabdruck, ändert sich nie |
| Push / Pull | hineinlegen / abholen |
| Registry | dein ganzes Lager in einer Region |

## Was nehme ich?
| In der Aufgabe steht | Nimm |
|---|---|
| Eigenes Image hochladen | [Image hochladen](image-hochladen.md) |
| Fremdes Image kopieren | [Image kopieren](image-kopieren.md) |
| Docker Hub über ECR | [Docker Hub](aufgaben/docker-hub.md) |
| Tag darf nie überschrieben werden | [Tags schützen](tags-schuetzen.md) |
| Alte Images automatisch weg | [Alte löschen](alte-loeschen.md) |
| Auf Schwachstellen prüfen | [Image Scan](image-scan.md), laufend: [Inspector](inspector.md) |
| Anderes Konto darf ziehen | [Anderes Konto](anderes-konto.md) |
| Kopie in zweiter Region | [Replikation](replikation.md) |
| Eigener Schlüssel | [KMS Schlüssel](kms-schluessel.md) |
| Zugriff ohne Internet | [VPC Endpoints](vpc-endpoints.md) |
| Intel und ARM | [Intel & ARM](intel-arm.md) |
| Immer genau dieses Image | [Digest](digest.md) |

## Neue Aufgabe? So gehst du vor
1. Region prüfen. ECR gilt pro Region.
2. Verschlüsselung und Name stimmen? Beides geht nur beim Anlegen.
3. Repository öffnen → **View push commands** und der Reihe nach ausführen.
4. Danach Regeln: Tags, Scan, Lifecycle.

## Prüfen
Repository öffnen: Dein Tag steht in der Liste.

## Typische Fehler
- `no basic auth credentials` → neu anmelden.
- `name unknown` → Repository fehlt oder falsche Region.
- `exec format error` → für die falsche Architektur (CPU-Art) gebaut.
- Mehr: [Fehlersuche Push und Pull](hilfe-image.md).

---

**Dienst:** ECR · **Stichwörter:** ecr, registry, docker, image, einfach erklärt, überblick, repository, tag, push, pull, unbekannte aufgabe
