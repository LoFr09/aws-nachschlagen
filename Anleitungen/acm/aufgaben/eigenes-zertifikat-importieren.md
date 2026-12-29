[Startseite](../../../README.md) · [Certificate Manager (ACM)](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# HTTPS ohne eigene Domain: Zertifikat selbst machen und importieren

**Dienst:** ACM · **Stichwörter:** zertifikat importieren, import certificate, selbstsigniert, self-signed, openssl, pem, private key, https listener, ohne domain, 443

## Aufgabe

Ein Load Balancer soll HTTPS anbieten. Es gibt keine Domain, also kannst du kein öffentliches Zertifikat bestätigen. Eine Warnung im Browser ist in Ordnung.

## Lösung

<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

Gibt es doch eine Zone in Route 53? Dann ein [richtiges Zertifikat](../zertifikat-anfordern-dns-validierung.md) nehmen. **Nie eine Private CA anlegen, die ist teuer.**

1. Region wählen: dieselbe wie der Load Balancer. Für CloudFront immer `us-east-1`.
2. CloudShell (Befehlszeile in der Konsole) öffnen und eingeben:

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout key.pem -out cert.pem \
  -subj "/CN=webshop.example.com" -addext "subjectAltName=DNS:webshop.example.com"
cat cert.pem key.pem
```

3. Certificate Manager → **Import a certificate**.
4. **Certificate body**: erster Text, von BEGIN CERTIFICATE bis END CERTIFICATE.
5. **Certificate private key**: zweiter Text, von BEGIN PRIVATE KEY bis END PRIVATE KEY.
6. **Certificate chain** leer lassen → weiter → **Import**.
7. Beim Load Balancer einen [Listener HTTPS 443](../../elb/https-listener-mit-acm-und-umleitung.md) mit diesem Zertifikat anlegen.
8. In der Security Group (Firewall) Port 443 öffnen.

</details>

## Prüfen

1. In ACM steht das Zertifikat mit **Issued** und Typ **Imported**.
2. `https://` und den DNS-Namen des Load Balancers öffnen. Nach der Warnung kommt die Seite.

## Wenn es nicht geht

- Import scheitert → Zeilen BEGIN und END mitkopieren. Der Schlüssel darf kein Passwort haben.
- Zertifikat fehlt in der Auswahl → falsche Region.
- Läuft bald ab → importierte erneuert ACM **nicht** selbst: [Neu importieren](../importiertes-zertifikat-erneuern.md).

## Aufräumen

Listener löschen, dann das Zertifikat. In der CloudShell `rm key.pem cert.pem`. Den Schlüssel nie in ein Repo legen.
