[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

**Vor dem Kopieren:** `111122223333` überall durch deine Kontonummer ersetzen. Sie steht in der Konsole oben rechts.

# Rechte mit dem IAM Policy Simulator prüfen

**Dienst:** IAM · **Stichwörter:** policy simulator, simulate-principal-policy, simulate-custom-policy, allowed, implicitdeny, explicitdeny, rechte testen, berechtigung prüfen, least privilege, context keys, mfa, region

## Ziel

Prüfen, ob ein Benutzer, eine Gruppe oder eine Rolle eine bestimmte Aktion auf einer bestimmten Ressource darf, ohne die Aktion wirklich auszuführen. Auch eine Policy testen, bevor sie angehängt wird.

## Voraussetzungen

Benutzer, Gruppe oder Rolle mit angehängten Policys existiert ([benutzer-und-gruppe-anlegen.md](benutzer-und-gruppe-anlegen.md), [rolle-fuer-ec2-mit-instance-profile.md](rolle-fuer-ec2-mit-instance-profile.md)). Du kennst die ARN der Ressource.

## Schritte in der Konsole

Der Simulator ist in der IAM-Konsole eingebaut. Die alte Einzelseite `policysim.aws.amazon.com` wird laut AWS nicht mehr gepflegt.

1. IAM öffnen, links **Policy simulator**.
2. Benutzer, Gruppe oder Rolle auswählen. Die Seitenleiste zeigt die angehängten Policys. Einzelne kannst du für den Test ausschliessen.
3. Aktionen hinzufügen, z. B. `s3:GetObject` und `s3:DeleteObject`.
4. Bei Aktionen mit Ressourcen die konkrete ARN eintragen, z. B. `arn:aws:s3:::firma-reports/*`. Sonst wird gegen alle Ressourcen getestet.
5. Hat die Policy Bedingungen (z. B. `aws:MultiFactorAuthPresent`, `aws:RequestedRegion`), die Werte bei den globalen Bedingungen eintragen.
6. Simulation starten. Jede Zeile zeigt allowed, implicitly denied oder explicitly denied mit kurzer Begründung.

Für eine noch nicht angehängte Policy: im Simulator in den Custom-Modus wechseln und die Policy einfügen.

## Schritte mit der CLI

```bash
# 1. Bestehende Identitaet testen (Benutzer, Gruppe oder Rolle)
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::111122223333:user/dev-benutzer1 \
  --action-names s3:GetObject s3:DeleteObject \
  --resource-arns "arn:aws:s3:::firma-reports/*" \
  --query 'EvaluationResults[].[EvalActionName,EvalDecision]' --output table

# 2. Mit Bedingung, z. B. ob die Region-Sperre greift
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::111122223333:role/report-ec2-rolle \
  --action-names ec2:RunInstances \
  --context-entries "ContextKeyName=aws:RequestedRegion,ContextKeyValues=us-east-1,ContextKeyType=string" \
  --query 'EvaluationResults[].[EvalActionName,EvalDecision]' --output table

# 3. Policy-Datei testen, bevor sie existiert
aws iam simulate-custom-policy \
  --policy-input-list file://report-bucket-lesen.json \
  --action-names s3:GetObject s3:PutObject \
  --resource-arns "arn:aws:s3:::firma-reports/*" \
  --query 'EvaluationResults[].[EvalActionName,EvalDecision]' --output table

# 4. Welche Context Keys braucht die Policy ueberhaupt?
aws iam get-context-keys-for-principal-policy \
  --policy-source-arn arn:aws:iam::111122223333:user/dev-benutzer1
```

## Prüfen, ob es geht

Mögliche Werte für `EvalDecision` laut CLI-Hilfe: `allowed`, `explicitDeny`, `implicitDeny`.

```
-------------------------------------
|      SimulatePrincipalPolicy      |
+-----------------+-----------------+
|  s3:GetObject   |  allowed        |
|  s3:DeleteObject|  implicitDeny   |
+-----------------+-----------------+
```

Erwartung bei Least Privilege: Was die Aufgabe erlaubt, ist `allowed`. Alles andere ist `implicitDeny` (nichts erlaubt es) oder `explicitDeny` (ein Deny greift).

## Typische Fehler

- Ergebnis `implicitDeny`, obwohl die Policy passt → Resource-ARN im Test stimmt nicht mit der ARN in der Policy überein (z. B. Bucket-ARN statt `bucket/*`) → dieselbe ARN wie in der Policy verwenden.
- Ergebnis `implicitDeny` bei Policys mit Condition → Context Key nicht mitgegeben → mit `get-context-keys-for-principal-policy` nachsehen und mit `--context-entries` setzen.
- Simulator sagt `allowed`, echt kommt trotzdem `AccessDenied` → der Simulator weicht laut AWS in manchen Fällen vom echten Verhalten ab (z. B. VPC Endpoint Policies, Rollenketten). Zusätzlich bei KMS-verschlüsselten Daten fehlt oft `kms:Decrypt` in der Key Policy oder IAM-Policy → zusätzlich echt testen.
- Simulator in der Konsole nicht gefunden → er heisst **Policy simulator** und steht links in der IAM-Navigation.

## Aufräumen

Nichts. Der Simulator ändert nichts im Konto.

## Passende Policys

- [../../Policy/grundlagen/policy-aufbau.md](../../Policy/grundlagen/policy-aufbau.md)
- [../../Policy/grundlagen/condition-operatoren.md](../../Policy/grundlagen/condition-operatoren.md)
- [../../Policy/iam/nur-eine-region.md](../../Policy/iam/nur-eine-region.md)
- [../../Policy/iam/nur-mit-mfa.md](../../Policy/iam/nur-mit-mfa.md)
- [../../Policy/iam/nur-von-ip.md](../../Policy/iam/nur-von-ip.md)
- [../../Policy/iam/permission-boundary.md](../../Policy/iam/permission-boundary.md)
