[Startseite](../../README.md) · [CloudFront](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Invalidation auslösen, damit neue Inhalte sichtbar werden

**Dienst:** CloudFront · **Stichwörter:** cloudfront, invalidation, invalidierung, cache leeren, cache löschen, alte version, neue inhalte, create-invalidation, paths, wildcard, /*

## Ziel
Nach einem neuen Upload in den Origin-Bucket liefert CloudFront sofort die neue Fassung statt der gecachten.

## Voraussetzungen
Distribution vorhanden, siehe [distribution-vor-privatem-s3-mit-oac.md](distribution-vor-privatem-s3-mit-oac.md).

## Schritte in der Konsole
1. CloudFront → Distribution wählen → Tab Invalidations → Create invalidation.
2. Pro Zeile einen Pfad, z. B. `/index.html` oder `/*` für alles. Pfade sind case sensitive.
3. Create invalidation. Eine gestartete Invalidation lässt sich nicht abbrechen.
4. In der Liste warten, bis der Status Completed zeigt.

## Schritte mit der CLI
```bash
DIST_ID=E1234567890ABC

# 1. Neue Fassung hochladen
aws s3 cp index.html s3://firma-reports/index.html

# 2. Invalidation: einzelne Datei oder alles. Pfade beginnen mit /, Wildcard in Anfuehrungszeichen
INV_ID=$(aws cloudfront create-invalidation --distribution-id $DIST_ID \
  --paths "/index.html" \
  --query Invalidation.Id --output text)
# alles: --paths "/*"

# 3. Warten, bis fertig
aws cloudfront wait invalidation-completed --distribution-id $DIST_ID --id $INV_ID
```

## Prüfen, ob es geht
```bash
aws cloudfront get-invalidation --distribution-id $DIST_ID --id $INV_ID --query Invalidation.Status
# erwartet: "Completed"

curl -s https://<dist-domain>/index.html | head -5
# erwartet: der neue Inhalt
```

## Typische Fehler
- `/*` ohne Anführungszeichen → die Shell setzt lokale Dateinamen ein → immer `"/*"`.
- CLI/API lehnt den Pfad ab → ohne führenden Schrägstrich (nur die Konsole erlaubt das) → mit `/` beginnen.
- Wildcard wirkt nicht → `*` steht nicht am Ende des Pfads und gilt dann als normales Zeichen → `*` nur ans Ende.
- Datei bleibt alt → Gross-/Kleinschreibung im Pfad falsch, Pfade sind case sensitive → exakt wie der Objektschlüssel.
- Nach der Invalidation immer noch alt → Browser-Cache → mit `curl` prüfen oder privates Fenster.
- `/` zeigt alt → das Default Root Object wird wie jede andere Datei invalidiert → `"/index.html"` angeben.
- Kosten: 1000 Pfade pro Monat und Konto sind gratis, `/*` zählt als ein Pfad → nicht dieselben Pfade mehrfach invalidieren.

## Aufräumen
Nichts. Invalidations lassen sich nicht löschen und verschwinden nicht aus der Liste.

## Passende Policys
- [../../Policy/cloudfront/cloudfront-invalidation.md](../../Policy/cloudfront/cloudfront-invalidation.md)
