[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Policy mit dem Access Analyzer prüfen

**Dienst:** IAM Access Analyzer · **Stichwörter:** access analyzer, validate-policy, policy prüfen, findings, SECURITY_WARNING, ERROR, INVALID_ACTION, PASS_ROLE_WITH_STAR_IN_RESOURCE, tippfehler in policy, zu viele rechte

## Ziel
AWS prüft deine Policy (Liste von Rechten) auf Tippfehler und zu weite Rechte, bevor du sie benutzt.

## Schritte in der Konsole
1. IAM → **Policies** → **Create policy**. Bei einer bestehenden: öffnen → **Edit**.
2. **JSON** wählen und die Policy einfügen.
3. Unten die Tabs **Security**, **Errors**, **Warnings** und **Suggestions** ansehen.
4. **Learn more** beim Eintrag zeigt die Lösung.
5. Korrigieren, bis **Errors** und **Security** auf 0 stehen.
6. **Next** → Name → **Create policy**. Bei einer bestehenden: **Save changes**.

**Check for new access** nicht anklicken, das kostet pro Prüfung.

Zum Üben, mit zwei Fehlern:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:GetObjekt", "Resource": "arn:aws:s3:::daten-bucket/*" },
    { "Effect": "Allow", "Action": "iam:PassRole", "Resource": "*" }
  ]
}
```
Richtig wäre `s3:GetObject` und bei `PassRole` der ARN (eindeutige Name) einer einzelnen Rolle, z. B. `arn:aws:iam::111122223333:role/lambda-report-rolle`.

## Andere Werte in der Aufgabe?
| Der Tab zeigt | Bedeutung |
|---|---|
| **Errors** | falsch geschrieben, muss weg |
| **Security** | zu viele Rechte, muss weg |
| **Warnings**, **Suggestions** | Hinweis, die Policy geht trotzdem |

## Prüfen
Bei der Übung: je ein Eintrag unter **Errors** und **Security**. Nach der Korrektur stehen beide auf 0.

## Typische Fehler
- Kein Fehler, aber der Zugriff geht nicht → hier wird nur die Policy selbst geprüft. Was jemand darf, zeigt der [Policy Simulator](policy-mit-simulator-pruefen.md).
- `AccessDenied` bei der Prüfung → dir fehlt `access-analyzer:ValidatePolicy`.

## Aufräumen
Übungs-Policy nicht speichern, sondern abbrechen.

## Mehr dazu
[IAM einfach erklärt](einfach-erklaert.md) · [Aufbau einer Policy](../../Policy/grundlagen/policy-aufbau.md) · [AWS: Alle Meldungen](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-reference-policy-checks.html)
