[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler)

# ECR einfach erklärt

**Dienst:** ECR · **Stichwörter:** ecr, registry, docker, image, einfach erklärt, überblick, repository, tag, push, pull, unbekannte aufgabe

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
| Eigenes Image hochladen | [Repository und Push](repository-anlegen-image-pushen.md) |
| Fremdes Image kopieren | [Image kopieren](image-aus-anderer-registry-kopieren.md) |
| Docker Hub über ECR | [Pull-Through-Cache](aufgaben/docker-hub-pull-through-cache.md) |
| Tag darf nie überschrieben werden | [Tag Immutability](image-tags-unveraenderlich.md) |
| Alte Images automatisch weg | [Lifecycle Policy](lifecycle-policy-setzen.md) |
| Auf Schwachstellen prüfen | [Scan](scan-ergebnis-ansehen.md), laufend: [Inspector](enhanced-scanning-mit-inspector.md) |
| Anderes Konto darf ziehen | [Repository Policy](repository-policy-fuer-anderes-konto.md) |
| Kopie in zweiter Region | [Replikation](replikation-in-andere-region.md) |
| Eigener Schlüssel | [KMS](verschluesselung-mit-kms.md) |
| Zugriff ohne Internet | [VPC Endpoints](zugriff-ueber-vpc-endpoints.md) |
| Intel und ARM | [Multi-Arch](multi-arch-image-pushen.md) |
| Immer genau dieses Image | [Digest](image-per-digest-verwenden.md) |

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
- Mehr: [Fehlersuche Push und Pull](fehlersuche-push-und-pull.md).
