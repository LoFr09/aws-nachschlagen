[Startseite](../../../README.md) · [S3](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Gelöschte oder überschriebene Datei zurückholen

**Dienst:** S3 · **Stichwörter:** versioning, versionierung, delete marker, löschmarkierung, wiederherstellen, alte version, versionen anzeigen, versehentlich gelöscht

## Aufgabe

Im Bucket ist Versioning an (S3 behält alte Fassungen). Eine Datei wurde gelöscht, eine andere mit falschem Inhalt überschrieben. Beide sollen wieder stimmen.

## Lösung

<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

S3 löscht mit Versioning nichts wirklich. Es legt eine **Löschmarkierung** obendrauf.

**Gelöschte Datei:**
1. Bucket öffnen → **Versionen anzeigen** (**Show versions**) einschalten.
2. Nur die **Löschmarkierung** (**Delete marker**) anhaken, nicht die Datei.
3. **Löschen** und bestätigen. Die Datei ist wieder da.

**Überschriebene Datei:**
1. Datei öffnen → Tab **Versions**.
2. Die richtige alte Version anhaken → **Actions** → **Download**.
3. Die Datei mit **gleichem Namen** wieder hochladen.

Der zweite Weg behält alle Versionen. Darum ist er sicherer, als die falsche Version zu löschen.

</details>

## Prüfen

**Versionen anzeigen** ausschalten. Beide Dateien stehen in der Liste. Öffnen und den Inhalt vergleichen.

## Wenn es nicht geht

- Keine alten Versionen da → Versioning war aus. Die Datei ist weg.
- Version statt Markierung gelöscht → **Das lässt sich nicht rückgängig machen.** Vor dem Klick zweimal schauen.
- Heruntergeladene Datei heisst anders → vor dem Hochladen umbenennen.

## Aufräumen

[Bucket mit Versionen leeren und löschen](../bucket-mit-versionen-leeren-und-loeschen.md)
