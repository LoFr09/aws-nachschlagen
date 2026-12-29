[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Nur eine Region erlauben

**Dienst:** IAM · **Stichwörter:** aws:RequestedRegion, region sperren, deny, NotAction, nur eu-central-1, us-east-1, explicit deny, globale dienste, region einschränken

## Ziel
Eine Gruppe darf nur in `eu-central-1` arbeiten. Dienste ohne Region, z. B. IAM, gehen weiter.

## Voraussetzungen
Die Gruppe `entwickler` hat schon normale Rechte: [Benutzer und Gruppe](benutzer-und-gruppe-anlegen.md). Diese Policy verbietet nur, sie erlaubt nichts.

## Schritte in der Konsole
1. IAM → **Policies** → **Create policy** → **JSON**.
2. Policy unten einfügen → **Next**.
3. Name `nur-eu-central-1` → **Create policy**.
4. **User groups** → `entwickler` → **Permissions** → **Add permissions** → **Attach policies**.
5. `nur-eu-central-1` ankreuzen → **Attach policies**.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "NotAction": ["cloudfront:*", "iam:*", "organizations:*", "route53:*", "sts:*", "support:*"],
      "Resource": "*",
      "Condition": { "StringNotEquals": { "aws:RequestedRegion": "eu-central-1" } }
    }
  ]
}
```
Das heisst: Verbiete alles ausser dieser Liste, wenn die Region nicht `eu-central-1` ist.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| zwei Regionen | `["eu-central-1", "eu-west-1"]` statt `"eu-central-1"` |
| Zertifikat für CloudFront | `"acm:*"` in die Liste `NotAction` |
| nur für eine Rolle | Policy an die Rolle hängen |
| nur aus dem Firmennetz | [Policy nach IP](../../Policy/iam/nur-von-ip.md) |

## Prüfen
Als Benutzer der Gruppe anmelden und EC2 öffnen. In Frankfurt geht es. Region oben rechts auf Irland stellen: Es kommen Fehler.

## Typische Fehler
- Auch in Frankfurt geht nichts → es fehlt eine Policy, die etwas erlaubt.
- Ein Dienst ohne Region ist gesperrt → in `NotAction` ergänzen.
- Du sperrst dich selbst aus → nie am eigenen Admin testen.

## Aufräumen
Policy zuerst von der Gruppe nehmen, dann löschen.

## Mehr dazu
[IAM einfach erklärt](einfach-erklaert.md) · [Policy-Vorlage](../../Policy/iam/nur-eine-region.md) · [AWS: Region sperren](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_examples_aws_deny-requested-region.html)
