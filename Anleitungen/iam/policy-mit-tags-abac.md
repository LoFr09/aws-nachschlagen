[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Rechte über Tags geben (ABAC)

**Dienst:** IAM, EC2 · **Stichwörter:** abac, tags, aws:PrincipalTag, aws:ResourceTag, attribute based access control, team, nur eigene instanzen, start stop nach tag, dry-run, UnauthorizedOperation

## Ziel
Tags sind Etiketten, z. B. `Team=web`. Wer das Etikett `web` trägt, darf nur Instanzen mit demselben Etikett starten und stoppen. Eine Policy reicht für alle Teams.

## Voraussetzungen
Zwei EC2-Instanzen nur zum Testen. Eine wird gestoppt.

## Schritte in der Konsole
1. EC2 → erste Instanz → **Tags** → **Manage tags** → `Team` = `web` → **Save**.
2. Zweite Instanz genauso, aber `Team` = `db`.
3. IAM → **Policies** → **Create policy** → **JSON**, Policy unten einfügen → **Next** → Name `instanzen-eigenes-team` → **Create policy**.
4. **Roles** → **Create role** → **AWS account** → **This account** → **Next**.
5. Policy ankreuzen → **Next** → Name `team-web-rolle`.
6. Unten bei Tags `Team` = `web` → **Create role**.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "ec2:DescribeInstances", "Resource": "*" },
    {
      "Effect": "Allow",
      "Action": ["ec2:StartInstances", "ec2:StopInstances"],
      "Resource": "arn:aws:ec2:*:*:instance/*",
      "Condition": {
        "StringEquals": { "aws:ResourceTag/Team": "${aws:PrincipalTag/Team}" }
      }
    }
  ]
}
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| anderes Tag | `Team` an beiden Stellen in der Policy |
| fester Wert, z. B. nur `test` | `"test"` statt `"${aws:PrincipalTag/Team}"` |
| Benutzer statt Rolle | Tag und Policy an den Benutzer |

## Prüfen
Name oben rechts → **Switch role** → `team-web-rolle`. Die Instanz `db` stoppen: verboten. Die Instanz `web` stoppen: geht. Andere Fehler auf der Seite sind normal.

## Typische Fehler
- Beides verboten → Tag fehlt, oder `Web` statt `web`.
- Liste ist leer → `ec2:DescribeInstances` ohne Bedingung lassen.
- Jemand ändert das Tag → `ec2:CreateTags` und `iam:TagRole` nicht erlauben.

## Aufräumen
Rolle, dann Policy löschen. Testinstanzen beenden, sie kosten.

## Mehr dazu
[IAM einfach erklärt](einfach-erklaert.md) · [Policy: ABAC](../../Policy/iam/abac-tags.md) · [AWS: Tutorial](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_attribute-based-access-control.html)
