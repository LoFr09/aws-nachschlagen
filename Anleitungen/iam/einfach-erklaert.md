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
| Person soll sich anmelden | [Benutzer und Gruppe erstellen](benutzer-und-gruppe-erstellen.md) |
| EC2 greift auf S3 zu | [Server darf auf AWS zugreifen (Rolle für EC2)](server-darf-auf-aws-zugreifen-rolle-fuer-ec2.md) |
| Lambda braucht Rechte | [Funktion erstellen (mit Rolle)](../lambda/funktion-erstellen-mit-rolle.md) |
| Container braucht sie | [Container darf auf S3 und anderes zugreifen (Task Role)](../ecs/container-darf-auf-s3-und-anderes-zugreifen-task-role.md) |
| «nur genau diese Rechte» | [Eigene Rechte schreiben und vergeben (Policy)](eigene-rechte-schreiben-und-vergeben-policy.md) |
| Zugriff aus anderem Konto | [Zugriff für ein anderes AWS-Konto (Rolle)](zugriff-fuer-ein-anderes-aws-konto-rolle.md) |
| GitHub ohne Schlüssel | [GitHub darf auf AWS zugreifen (OIDC)](github-darf-auf-aws-zugreifen-oidc.md) |
| nur eine Region | [Nur eine Region erlauben](nur-eine-region-erlauben.md) |
| nur mit Handy-Code | [Anmeldung mit zweitem Faktor (MFA)](anmeldung-mit-zweitem-faktor-mfa.md) |
| nur aus dem Firmennetz | [Nur von bestimmten IP-Adressen erlaubt](../../Policy/iam/nur-von-bestimmten-ip-adressen-erlaubt.md) |
| «darf höchstens …» | [Obergrenze für Rechte setzen (Permissions Boundary)](obergrenze-fuer-rechte-setzen-permissions-boundary.md) |
| jedes Team nur seine Server | [Rechte nach Etikett vergeben (Tags)](rechte-nach-etikett-vergeben-tags.md) |
| alte Schlüssel | [Wer hat sich wann angemeldet? (Credential Report)](wer-hat-sich-wann-angemeldet-credential-report.md) |

## Neue Aufgabe? So gehst du vor
1. **Wer**? Person: Gruppe, Dienst: Rolle.
2. **Was** genau tun? Das sind die Aktionen.
3. **Worauf?** Das ist der ARN.
4. [Vorlage suchen](../../Policy/INDEX.md), anpassen, anhängen.

## Prüfen
Mit dem [Policy Simulator](testen-was-ein-benutzer-darf-policy-simulator.md).

## Typische Fehler
- `AccessDenied` → [Meldung lesen](aufgaben/accessdenied-beheben.md), sie nennt das fehlende Recht.
- Erlaubt und trotzdem verboten → ein `Deny` gewinnt immer.
- Dienst kann die Rolle nicht benutzen → Trust Policy nennt den falschen Dienst.

---

**Dienst:** IAM · **Stichwörter:** iam, einfach erklärt, überblick, benutzer, gruppe, rolle, policy, welche rechte, unbekannte aufgabe
