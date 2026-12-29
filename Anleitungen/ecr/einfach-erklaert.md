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
| Eigenes Image hochladen | [Eigenes Image hochladen (Push)](eigenes-image-hochladen-push.md) |
| Fremdes Image kopieren | [Fremdes Image nach AWS kopieren](fremdes-image-nach-aws-kopieren.md) |
| Docker Hub über ECR | [Image von Docker Hub über AWS holen](aufgaben/image-von-docker-hub-ueber-aws-holen.md) |
| Tag darf nie überschrieben werden | [Versionen dürfen nicht überschrieben werden (Tag Immutability)](versionen-duerfen-nicht-ueberschrieben-werden-tag-immutability.md) |
| Alte Images automatisch weg | [Alte Images automatisch löschen (Lifecycle)](alte-images-automatisch-loeschen-lifecycle.md) |
| Auf Schwachstellen prüfen | [Hat das Image Sicherheitslücken? (Scan)](hat-das-image-sicherheitsluecken-scan.md), laufend: [Images laufend auf Lücken prüfen (Inspector)](images-laufend-auf-luecken-pruefen-inspector.md) |
| Anderes Konto darf ziehen | [Anderes Konto darf Images holen](anderes-konto-darf-images-holen.md) |
| Kopie in zweiter Region | [Images in eine andere Region kopieren (Replikation)](images-in-eine-andere-region-kopieren-replikation.md) |
| Eigener Schlüssel | [Images mit eigenem Schlüssel verschlüsseln (KMS)](images-mit-eigenem-schluessel-verschluesseln-kms.md) |
| Zugriff ohne Internet | [Images ohne Internet holen (VPC Endpoints)](images-ohne-internet-holen-vpc-endpoints.md) |
| Intel und ARM | [Ein Image für Intel und ARM](ein-image-fuer-intel-und-arm.md) |
| Immer genau dieses Image | [Immer genau dasselbe Image benutzen (Digest)](immer-genau-dasselbe-image-benutzen-digest.md) |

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
- Mehr: [Fehlersuche Push und Pull](hilfe-image-hochladen-oder-holen-geht-nicht.md).

---

**Dienst:** ECR · **Stichwörter:** ecr, registry, docker, image, einfach erklärt, überblick, repository, tag, push, pull, unbekannte aufgabe
