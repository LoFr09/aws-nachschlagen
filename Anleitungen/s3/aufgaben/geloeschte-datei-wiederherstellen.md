[Startseite](../../../README.md) · [S3](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

Springen: [Lösung](#lösung) · [Prüfen](#prüfen) · [Fehler](#wenn-es-nicht-geht) · [Aufräumen](#aufräumen)

# Gelöschte oder überschriebene Datei zurückholen

**Dienst:** S3 · **Stichwörter:** versioning, versionierung, delete marker, löschmarkierung, wiederherstellen, alte version, versionen anzeigen, versehentlich gelöscht

## Aufgabe

In einem Bucket mit Versionierung wurde eine Datei gelöscht und eine andere mit falschem Inhalt überschrieben. Beide sollen wieder stimmen.

## Lösung

*Was passiert ist:* Mit Versionierung löscht S3 nichts wirklich. Es legt eine **Löschmarkierung** obendrauf. Nimmst du sie weg, ist die Datei wieder da.

**Gelöschte Datei:** Bucket > Objekte > **Versionen anzeigen** einschalten > die **Löschmarkierung** wählen (nicht die Datei!) > löschen.

**Überschriebene Datei:** die richtige alte Version herunterladen und wieder hochladen. Oder mit der CLI kopieren:

```bash
aws s3api list-object-versions --bucket firma-reports --prefix bericht.txt \
  --query '{Versionen:Versions[].[VersionId,LastModified,IsLatest],Marker:DeleteMarkers[].[VersionId,IsLatest]}'

# gelöscht: Marker entfernen
aws s3api delete-object --bucket firma-reports --key bericht.txt --version-id VERSION-DES-MARKERS

# überschrieben: alte Version wieder zur neusten machen
aws s3api copy-object --bucket firma-reports --key bericht.txt \
  --copy-source "firma-reports/bericht.txt?versionId=ALTE-VERSION"
```

## Prüfen

```bash
aws s3 cp s3://firma-reports/bericht.txt -
```

## Wenn es nicht geht

- Keine alten Versionen da → Versionierung war vorher aus. Dann ist die Datei weg.
- Datei endgültig weg → es wurde eine Version mit ID gelöscht statt der Markierung. **Das lässt sich nicht rückgängig machen**, darum vor dem Klick zweimal schauen.

## Aufräumen

Ein Bucket mit Versionen lässt sich erst löschen, wenn **alle** Versionen und Markierungen weg sind. In der Konsole macht das «Leeren».
