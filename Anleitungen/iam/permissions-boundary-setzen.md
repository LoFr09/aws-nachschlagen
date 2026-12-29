[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Permissions Boundary setzen

**Dienst:** IAM · **Stichwörter:** permissions boundary, grenze, maximale rechte, delegieren, put-role-permissions-boundary, put-user-permissions-boundary, iam:PermissionsBoundary, implicit deny, no permissions boundary allows

## Ziel
Eine Boundary ist ein Zaun um die Rechte. Auch mit `AdministratorAccess` geht nur, was innerhalb des Zauns liegt.

## Schritte in der Konsole
1. IAM → **Policies** → **Create policy** → **JSON**, Policy unten einfügen → **Next**.
2. Name `Grenze` → **Create policy**.
3. **Roles** → **Create role** → **AWS account** → **This account** → **Next**.
4. `AdministratorAccess` ankreuzen → **Next** → Name `entwickler-rolle` → **Create role**.
5. **Policies** → `Grenze` → Tab **Entities attached** → **Set this policy as a permissions boundary**.
6. `entwickler-rolle` ankreuzen → **Set permissions boundary**.

Der Zaun: nur S3 und CloudWatch Logs.
```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": ["s3:*", "logs:*"], "Resource": "*" }
  ]
}
```

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| andere Dienste erlaubt | Liste bei `Action` |
| Benutzer statt Rolle | bei Schritt 6 den Benutzer ankreuzen |
| Rolle gibt es schon | Schritte 3 und 4 weglassen |
| «darf Rollen nur mit Boundary anlegen» | [diese Policy](../../Policy/iam/permission-boundary.md) |

## Prüfen
**Policy simulator** → `entwickler-rolle` → Aktionen `s3:ListAllMyBuckets` und `ec2:DescribeInstances` testen. Erwartet: S3 erlaubt, EC2 verboten.

## Typische Fehler
- Alles ist verboten → eine Boundary gibt keine Rechte. Die Rolle braucht auch eine normale Policy.
- `no permissions boundary allows` → die Aktion fehlt in `Grenze`.
- `Grenze` lässt sich nicht löschen → sie hängt noch an einer Rolle oder einem Benutzer.

## Aufräumen
Zuerst die Rolle löschen, dann `Grenze`. Nie zuerst die Boundary entfernen, sonst gelten sofort volle Admin-Rechte.

## Mehr dazu
[IAM einfach erklärt](einfach-erklaert.md) · [Policy Simulator](policy-mit-simulator-pruefen.md) · [AWS: Permissions Boundaries](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html)
