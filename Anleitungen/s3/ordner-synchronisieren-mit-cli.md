[Startseite](../../README.md) · [S3](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Ordner mit dem Bucket synchronisieren

**Dienst:** S3 · **Stichwörter:** s3, sync, aws s3 sync, ordner hochladen, ordner herunterladen, abgleichen, spiegeln, backup, delete, dryrun, exclude, include, exact-timestamps

## Ziel
Ein Ordner und der Bucket haben denselben Inhalt. Übertragen wird nur, was neu oder geändert ist.

Einmal hochladen geht in der Konsole. **Abgleichen geht nur mit der CLI** (Befehlszeile).

## Schritte in der Konsole
Einmal hochladen:
1. S3 → Bucket öffnen → **Upload**.
2. **Add folder** → Ordner wählen → **Upload**.

Abgleichen:
1. Oben in der Konsole **CloudShell** öffnen. Sie kennt nur ihre eigenen Dateien, nicht die auf deinem PC. Vom PC: **Actions** → **Upload file**.
2. Probelauf eingeben. Er zeigt nur, was passieren würde.
3. Stimmt die Liste, ohne `--dryrun` nochmals.

```bash
aws s3 sync website/ s3://firma-reports/website/ --dryrun
aws s3 sync website/ s3://firma-reports/website/
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| herunterladen | zuerst `s3://…`, dann den Ordner schreiben |
| von Bucket zu Bucket | beide mit `s3://…` |
| im Ziel löschen, was in der Quelle fehlt | `--delete` anhängen |
| Dateien auslassen | `--exclude "*.log"` anhängen |

## Prüfen
Bucket öffnen → die Dateien sind da. Der Probelauf zeigt nichts mehr an.

## Typische Fehler
- Dateien im Ziel sind weg → `--delete` mit falscher Richtung. Immer zuerst `--dryrun`.
- `AccessDenied` → du brauchst [diese Rechte](../../Policy/s3/s3-lesen-schreiben-auflisten.md). `s3:ListBucket` gilt für den Bucket ohne `/*`.
- `AccessDenied` nur bei KMS-Bucket → `kms:GenerateDataKey` fehlt.
- `--include` wirkt nicht → `--exclude "*"` muss davor stehen.

## Aufräumen
Ordner im Bucket markieren → **Delete**.

## Mehr dazu
[S3 einfach erklärt](einfach-erklaert.md) · [Automatisch kopieren: Replikation](replikation.md) · [AWS: S3-Befehle](https://docs.aws.amazon.com/cli/latest/userguide/cli-services-s3-commands.html)
