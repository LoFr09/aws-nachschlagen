[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Prüfen](#prüfen) · [Fehler](#typische-fehler)

# IAM einfach erklärt

**Dienst:** IAM · **Stichwörter:** iam, einfach erklärt, überblick, benutzer, gruppe, rolle, policy, welche rechte, unbekannte aufgabe

## Ziel
IAM ist der Schlüsseldienst von AWS. Er bestimmt, wer welche Tür öffnen darf.

## Wörter
| Wort | Heisst |
|---|---|
| User | eine Person mit Passwort |
| Group | Personen mit gleichen Rechten |
| Role | Rechte zum Ausleihen, für Dienste und Personen |
| Policy | Liste, was erlaubt oder verboten ist |
| Trust Policy | wer die Rolle ausleihen darf |
| ARN | eindeutiger Name einer Sache in AWS |

## Was nehme ich?
| In der Aufgabe steht | Nimm |
|---|---|
| Person soll sich anmelden | [Benutzer in Gruppe](benutzer-und-gruppe-anlegen.md) |
| EC2 greift auf S3 zu | [Rolle für EC2](rolle-fuer-ec2-mit-instance-profile.md) |
| Lambda braucht Rechte | [Rolle der Funktion](../lambda/funktion-mit-eigener-rolle-erstellen.md) |
| Container braucht sie | [Task Role](../ecs/task-role-fuer-aws-zugriff.md) |
| «nur genau diese Rechte» | [eigene Policy](eigene-policy-anlegen-und-anhaengen.md) |
| Zugriff aus anderem Konto | [Rolle mit Vertrauen](rolle-fuer-anderes-konto.md) |
| GitHub ohne Schlüssel | [OIDC](oidc-rolle-fuer-github-actions.md) |
| nur eine Region | [Region sperren](policy-nur-eine-region-erlauben.md) |
| nur mit Handy-Code | [MFA](mfa-fuer-benutzer-aktivieren.md) |
| nur aus dem Firmennetz | [Policy nach IP](../../Policy/iam/nur-von-ip.md) |
| «darf höchstens …» | [Boundary](permissions-boundary-setzen.md) |
| jedes Team nur seine Server | [Tags](policy-mit-tags-abac.md) |
| alte Schlüssel | [Credential Report](credential-report-und-letzte-nutzung.md) |

## Neue Aufgabe? So gehst du vor
1. **Wer**? Person: Gruppe, Dienst: Rolle.
2. **Was** genau tun? Das sind die Aktionen.
3. **Worauf?** Das ist der ARN.
4. [Vorlage suchen](../../Policy/INDEX.md), anpassen, anhängen.

## Prüfen
Mit dem [Policy Simulator](policy-mit-simulator-pruefen.md).

## Typische Fehler
- `AccessDenied` → [Meldung lesen](aufgaben/accessdenied-beheben.md), sie nennt das fehlende Recht.
- Erlaubt und trotzdem verboten → ein `Deny` gewinnt immer.
- Dienst kann die Rolle nicht benutzen → Trust Policy nennt den falschen Dienst.
