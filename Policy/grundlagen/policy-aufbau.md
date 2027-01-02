# Policy Aufbau

**Stichwörter:** policy, aufbau, effect, action, resource, condition, principal, sid, version, deny, allow, notaction, Wie eine Policy aussieht

## Wofür

Welche Teile eine Policy hat und wie AWS entscheidet.

## Vorlage

| Teil | Bedeutung |
|---|---|
| `Version` | Immer `"2012-10-17"`. |
| `Statement` | Liste von Regeln. |
| `Sid` | Freier Name der Regel, optional. |
| `Effect` | `Allow` oder `Deny`. |
| `Principal` | **Nur in ressourcenbasierten Policys** (Bucket Policy, Trust Policy, Key Policy): wer gemeint ist. In IAM-Policys fehlt er. |
| `Action` | `dienst:Aktion`, Platzhalter erlaubt (`s3:Get*`). |
| `NotAction` | Alles ausser diesen Aktionen. |
| `Resource` | ARN, auf den die Regel wirkt. |
| `Condition` | Zusatzbedingung, z. B. IP, Tag, MFA. |

**Entscheid:** Ohne Allow ist alles verboten. Ein ausdrückliches Deny schlägt jedes Allow.

## Darauf achten

IAM-Policy hängt an Benutzer/Gruppe/Rolle, ohne `Principal`. Ressourcenbasierte Policy hängt an der Ressource, immer mit `Principal`.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
