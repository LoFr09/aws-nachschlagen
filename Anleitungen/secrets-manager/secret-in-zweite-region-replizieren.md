[Startseite](../../README.md) · [Secrets Manager](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Secret in eine zweite Region replizieren

**Dienst:** Secrets Manager · **Stichwörter:** secrets manager, replikation, replica, replicate-secret-to-regions, zweite region, disaster recovery, remove-regions-from-replication, stop-replication-to-replica, promote

## Ziel
Dasselbe Secret (Passwort im Tresor) gibt es auch in einer zweiten Region. Änderst du das Original, ändert sich die Kopie mit.

## Schritte in der Konsole
1. Secrets Manager in `eu-central-1` → Secret `demo/global` öffnen.
2. Tab **Replication** → **Replicate secret**.
3. AWS Region **Europe (Ireland)** wählen.
4. Encryption key lassen → **Replicate**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| eigener KMS-Key | bei Schritt 4 einen Key wählen, der in der Zielregion liegt |
| noch eine Region | Tab **Replication** → **Add Region** |
| Hauptregion fällt aus | in der Zielregion Secret öffnen → **Promote to standalone secret** |
| Datenbank auch in zweiter Region | im Secret steht weiter die alte Adresse, neues Feld dafür ergänzen |

## Prüfen
1. Tab **Replication**: Die Region steht dort ohne Fehler.
2. Oben rechts auf Irland wechseln → Secret öffnen → **Retrieve secret value**: gleicher Wert.

## Typische Fehler
- Kopieren scheitert → in der Zielregion gibt es schon ein Secret mit diesem Namen.
- Ändern in Irland geht nicht → Kopien kann man nur lesen. In Frankfurt ändern.
- Anwendung in Irland findet es nicht → im ARN (eindeutigen Namen) steht die Region. In Code und Policy `eu-west-1` eintragen.

## Aufräumen
1. In Frankfurt: **Replication** → Kopie wählen → **Actions** → **Delete Replica**.
2. Danach das Original: **Actions** → **Delete secret**.

Jede Kopie kostet wie ein eigenes Secret. Selbständig gemachte Kopien löschst du in ihrer Region.

## Mehr dazu
[Secrets Manager einfach erklärt](einfach-erklaert.md) · [AWS: Secrets replizieren](https://docs.aws.amazon.com/secretsmanager/latest/userguide/replicate-secrets.html) · [AWS: Kopie selbständig machen](https://docs.aws.amazon.com/secretsmanager/latest/userguide/standalone-secret.html)
