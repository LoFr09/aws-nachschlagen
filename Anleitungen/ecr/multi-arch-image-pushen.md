[Startseite](../../README.md) · [ECR](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Image für x86 und ARM unter einem Tag pushen

**Dienst:** ECR · **Stichwörter:** ecr, multi-arch, multi-platform, arm64, amd64, graviton, buildx, manifest list, image index, exec format error

## Ziel
`webshop:multi` läuft auf x86 (amd64) und auf Graviton (arm64). Docker und ECS nehmen automatisch die passende Variante.

## Voraussetzungen
- Repository `webshop`: [Repository anlegen, Image pushen](repository-anlegen-image-pushen.md).
- Docker mit buildx.

## Schritte in der Konsole
Geht nur mit Docker, siehe CLI. Danach zeigt ECR → `webshop` das Tag `multi` und zwei Images ohne Tag, eines pro Architektur.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
KONTO=$(aws sts get-caller-identity --query Account --output text)
REG=$KONTO.dkr.ecr.$AWS_REGION.amazonaws.com

# 1. Dockerfile
echo '<h1>Webshop</h1>' > index.html
cat > Dockerfile <<'EOF'
FROM public.ecr.aws/docker/library/nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EOF

# 2. Builder, der mehrere Plattformen kann (einmal pro Rechner)
docker buildx create --name multi --driver docker-container --bootstrap --use

# 3. Anmelden, für beide bauen und direkt pushen
aws ecr get-login-password | docker login --username AWS --password-stdin $REG
docker buildx build --platform linux/amd64,linux/arm64 --provenance=false \
  -t $REG/webshop:multi --push .
```
Meldet ein `RUN`-Schritt `exec format error`, fehlt die Emulation:
```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

## Prüfen, ob es geht
```bash
docker buildx imagetools inspect $REG/webshop:multi
```
Erwartet: zwei Einträge, `Platform: linux/amd64` und `Platform: linux/arm64`.

ECS auf Graviton: in der Task Definition `"cpuArchitecture": "ARM64"` bei `runtimePlatform` setzen, Image-URI bleibt gleich.

## Typische Fehler
- `Multi-platform build is not supported for the docker driver` → Builder aus Schritt 2 anlegen.
- `exec format error` im Container → mit beiden Plattformen neu bauen.
- Image ist lokal nicht da → mit `docker pull` holen, `--push` lädt nur hoch.
- Lambda lehnt das Image ab → für Lambda nur eine Plattform bauen.

## Aufräumen
```bash
aws ecr batch-delete-image --repository-name webshop --image-ids imageTag=multi
docker buildx rm multi
```
Die zwei Images ohne Tag danach löschen: [Images von Hand löschen](image-loeschen-und-aufraeumen.md).

## Mehr dazu
- [AWS: Multi-Architecture-Image pushen](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-multi-architecture-image.html)
- [Docker: Multi-platform builds](https://docs.docker.com/build/building/multi-platform/)
