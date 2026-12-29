[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Rechte mit dem IAM Policy Simulator prüfen

**Dienst:** IAM · **Stichwörter:** policy simulator, simulate-principal-policy, simulate-custom-policy, allowed, implicitdeny, explicitdeny, rechte testen, berechtigung prüfen, least privilege, context keys, mfa, region

## Ziel
Der Simulator sagt dir, ob jemand etwas darf. Er führt nichts wirklich aus.

## Schritte in der Konsole
1. IAM → **Policy simulator**.
2. Benutzer, Gruppe oder Rolle auswählen. Links stehen die angehängten Policys (Listen von Rechten).
3. Aktionen hinzufügen, z. B. `s3:GetObject` und `s3:DeleteObject`.
4. Als Ressource den genauen ARN (eindeutiger Name) eintragen, z. B. `arn:aws:s3:::firma-reports/*`.
5. Stehen Bedingungen da, z. B. `aws:RequestedRegion`, ihre Werte eintragen.
6. Simulation starten.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Policy ist noch nicht angehängt | in den Custom-Modus wechseln und Policy einfügen |
| nur mit MFA erlaubt | `aws:MultiFactorAuthPresent` einmal `true`, einmal `false` |
| nur in einer Region erlaubt | `aws:RequestedRegion` mit beiden Regionen testen |
| welche Policy ist schuld? | links einzelne Policys ausschliessen, nochmals starten |

## Prüfen
| Ergebnis | Heisst |
|---|---|
| allowed | erlaubt |
| implicitly denied | keine Policy erlaubt es |
| explicitly denied | eine Policy verbietet es |

Erlaubt darf nur sein, was die Aufgabe verlangt.

## Typische Fehler
- Verboten, obwohl die Policy passt → ARN genau wie in der Policy schreiben, mit oder ohne `/*`.
- Verboten bei einer Policy mit Bedingung → Wert der Bedingung fehlt, Schritt 5.
- Erlaubt, aber in echt `AccessDenied` → der Simulator sieht nicht alles, z. B. Endpoint Policys. Oft fehlt `kms:Decrypt`. Immer auch echt testen.

## Aufräumen
Nichts. Der Simulator ändert nichts.

## Mehr dazu
[IAM einfach erklärt](einfach-erklaert.md) · [«AccessDenied» beheben](aufgaben/accessdenied-beheben.md) · [Bedingungen in Policys](../../Policy/grundlagen/condition-operatoren.md) · [AWS: Policy Simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)
