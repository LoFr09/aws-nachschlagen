[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# IAM einfach erklärt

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
| Person soll sich anmelden | [Benutzer & Gruppe](benutzer-gruppe.md) |
| EC2 greift auf S3 zu | [EC2 Rolle](ec2-rolle.md) |
| Lambda braucht Rechte | [Funktion erstellen](../lambda/funktion-erstellen.md) |
| Container braucht sie | [Task Role](../ecs/task-role.md) |
| «nur genau diese Rechte» | [Policy schreiben](policy-schreiben.md) |
| Zugriff aus anderem Konto | [Anderes Konto](anderes-konto.md) |
| GitHub ohne Schlüssel | [GitHub Zugriff](github-zugriff.md) |
| nur eine Region | [Region beschränken](region-beschraenken.md) |
| nur mit Handy-Code | [MFA](mfa.md) |
| nur aus dem Firmennetz | [Nur IP](../../Policy/iam/nur-ip.md) |
| «darf höchstens …» | [Rechte Obergrenze](rechte-obergrenze.md) |
| jedes Team nur seine Server | [Tag Rechte](tag-rechte.md) |
| alte Schlüssel | [Anmelde Bericht](anmelde-bericht.md) |

## Neue Aufgabe? So gehst du vor
1. **Wer**? Person: Gruppe, Dienst: Rolle.
2. **Was** genau tun? Das sind die Aktionen.
3. **Worauf?** Das ist der ARN.
4. [Vorlage suchen](../../Policy/INDEX.md), anpassen, anhängen.

## Prüfen
Mit dem [Policy Simulator](rechte-testen.md).

## Typische Fehler
- `AccessDenied` → [Meldung lesen](aufgaben/accessdenied.md), sie nennt das fehlende Recht.
- Erlaubt und trotzdem verboten → ein `Deny` gewinnt immer.
- Dienst kann die Rolle nicht benutzen → Trust Policy nennt den falschen Dienst.

---

**Dienst:** IAM · **Stichwörter:** iam, einfach erklärt, überblick, benutzer, gruppe, rolle, policy, welche rechte, unbekannte aufgabe
