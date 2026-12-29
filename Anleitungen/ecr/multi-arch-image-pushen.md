[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Image für x86 und ARM unter einem Tag pushen

**Dienst:** ECR · **Stichwörter:** ecr, multi-arch, multi-platform, arm64, amd64, graviton, buildx, manifest list, image index, exec format error

## Ziel
Es gibt zwei CPU-Arten: x86 (amd64) und ARM (arm64, bei AWS Graviton). `webshop:multi` läuft auf beiden. Docker und ECS nehmen selbst die passende Variante.

## Voraussetzungen
[Repository `webshop`](repository-anlegen-image-pushen.md) samt Ordner mit `Dockerfile`, Docker mit buildx (Zusatz zum Bauen).

## Schritte in der Konsole
1. ECR → **Repositories** → `webshop` → **View push commands**.
2. Den ersten Befehl (Anmelden) im Terminal ausführen.
3. Gebaut wird nur mit Docker. Im Ordner mit dem `Dockerfile`, mit deiner Kontonummer:

```bash
docker buildx create --name multi --driver docker-container --bootstrap --use
docker buildx build --platform linux/amd64,linux/arm64 --provenance=false \
  -t 111122223333.dkr.ecr.eu-central-1.amazonaws.com/webshop:multi --push .
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Nur Graviton | `--platform linux/arm64` |
| ECS auf Graviton | Task Definition: **Linux/ARM64**, Image bleibt gleich |
| Für Lambda | nur **eine** Plattform bauen |

## Prüfen
ECR → `webshop`: Tag `multi` und zwei Images ohne Tag, eines pro CPU-Art.

## Typische Fehler
- `Multi-platform build is not supported` → erster Befehl aus Schritt 3 fehlt.
- `exec format error` beim Bauen → einmal `docker run --privileged --rm tonistiigi/binfmt --install all`.
- `exec format error` im Container → mit beiden Plattformen neu bauen.
- Image ist lokal nicht da → normal, `--push` lädt nur hoch.

## Aufräumen
Zuerst `multi` löschen, dann die zwei Images ohne Tag: [Images löschen](image-loeschen-und-aufraeumen.md). Lokal: `docker buildx rm multi`.

## Mehr dazu
[ECR einfach erklärt](einfach-erklaert.md) · [AWS: Multi-Arch](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-multi-architecture-image.html) · [Docker: Multi-platform](https://docs.docker.com/build/building/multi-platform/)
