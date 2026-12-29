[Startseite](../../README.md) · [Certificate Manager (ACM)](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Importiertes Zertifikat erneuern

**Dienst:** ACM · **Stichwörter:** acm, reimport, import-certificate, importiert, imported, ablauf, erneuern, gleiche arn, openssl, pem, private key, zertifikatskette, chain, fileb

## Ziel
Ein importiertes Zertifikat durch ein neues ersetzen. ACM erneuert importierte **nie** selbst. Am Load Balancer oder bei CloudFront änderst du nichts.

## Voraussetzungen
- [Importiertes Zertifikat](aufgaben/eigenes-zertifikat-importieren.md).
- Neues Zertifikat und Schlüssel als Text (PEM), Schlüssel ohne Passwort.
- Gleicher Schlüsseltyp und gleiche Grösse, z. B. RSA 2048.

## Schritte in der Konsole
1. Nur wenn selbst gemacht: neues Zertifikat in der CloudShell (Befehlszeile in der Konsole) erzeugen und anzeigen.

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout neu-key.pem -out neu.pem \
  -subj "/CN=webshop.example.com" -addext "subjectAltName=DNS:webshop.example.com"
cat neu.pem neu-key.pem
```

2. Certificate Manager → das **alte** Zertifikat öffnen → **Reimport certificate**.
3. **Certificate body**: Text aus `neu.pem`, mit den Zeilen BEGIN und END.
4. **Certificate private key**: Text aus `neu-key.pem`.
5. **Certificate chain** (Kette des Ausstellers): bei selbst gemacht leer lassen.
6. Weiter bis zur Übersicht → **Reimport**.

## Prüfen
Zertifikat öffnen: **Not after** zeigt das neue Datum.

## Typische Fehler
- Zweites Zertifikat entstanden → **Import** statt **Reimport** gewählt. Das neue löschen, nochmals.
- Abgelehnt → anderer Schlüsseltyp oder andere Grösse.
- Fehler beim Schlüssel → er hat ein Passwort. Entfernen: `openssl rsa -in key.pem -out neu-key.pem`.
- Fehler bei der Kette → nur Zertifikate des Ausstellers hinein, nicht das eigene.

## Aufräumen
In der CloudShell `rm neu-key.pem neu.pem`. Den Schlüssel nie in ein Repo legen.

## Mehr dazu
[ACM einfach erklärt](einfach-erklaert.md) · [Ablauf überwachen](ablauf-ueberwachen-mit-cloudwatch.md) · AWS: [Reimport](https://docs.aws.amazon.com/acm/latest/userguide/import-reimport.html), [Voraussetzungen](https://docs.aws.amazon.com/acm/latest/userguide/import-certificate-prerequisites.html)
