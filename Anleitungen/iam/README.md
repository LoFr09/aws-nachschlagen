[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# IAM

Wofür: wer darf was.

**Neu hier oder unbekannte Aufgabe? Zuerst: [IAM einfach erklärt](einfach-erklaert.md)**

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [«AccessDenied» beheben, ohne zu viel zu erlauben](aufgaben/accessdenied-beheben.md) | accessdenied, not authorized to perform, fehlersuche, explicit deny, implicit deny, bucket arn, objekt arn, least privilege, simulator, passrole |
| [Lambda schreibt Dateien in einen privaten S3-Bucket](../ablaeufe/lambda-schreibt-in-s3.md) | lambda, python, s3, putobject, ausführungsrolle, execution role, least privilege, reports, präfix, block public access, test event, accessdenied |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [IAM einfach erklärt](einfach-erklaert.md) | iam, einfach erklärt, überblick, benutzer, gruppe, rolle, policy, welche rechte, unbekannte aufgabe |
| [Policy mit dem Access Analyzer prüfen](access-analyzer-policy-pruefen.md) | access analyzer, validate-policy, policy prüfen, findings, SECURITY_WARNING, ERROR, INVALID_ACTION, PASS_ROLE_WITH_STAR_IN_RESOURCE, tippfehler in policy, zu viele rechte |
| [IAM-Benutzer und Gruppe anlegen, Rechte über die Gruppe geben](benutzer-und-gruppe-anlegen.md) | iam user, benutzer, gruppe, user group, add-user-to-group, attach-group-policy, konsolenzugang, login profile, passwort, readonlyaccess, least privilege |
| [Credential Report und letzte Nutzung](credential-report-und-letzte-nutzung.md) | credential report, audit, letzte nutzung, last accessed, unbenutzte benutzer, mfa fehlt, alter schlüssel, password_last_used, access_key_1_last_used_date, get-service-last-accessed-details, zu viele rechte |
| [Eigene IAM-Policy anlegen, anhängen und ändern](eigene-policy-anlegen-und-anhaengen.md) | customer managed policy, eigene policy, create-policy, attach-role-policy, attach-group-policy, policy version, json editor, least privilege, resource arn, inline policy, put-role-policy |
| [MFA für einen IAM-Benutzer aktivieren und erzwingen](mfa-fuer-benutzer-aktivieren.md) | mfa, multi-factor authentication, zwei-faktor, virtual mfa, authenticator app, totp, enable-mfa-device, create-virtual-mfa-device, aws:multifactorauthpresent, nur mit mfa, security credentials |
| [OIDC-Rolle für GitHub Actions](oidc-rolle-fuer-github-actions.md) | oidc, github actions, openid connect, identity provider, AssumeRoleWithWebIdentity, token.actions.githubusercontent.com, ohne access key, id-token write, sub claim, immutable subject, deployment |
| [Passwort-Richtlinie für IAM-Benutzer setzen](passwort-richtlinie-setzen.md) | password policy, passwort-richtlinie, kennwortrichtlinie, account settings, update-account-password-policy, mindestlänge, passwortablauf, max password age, password reuse, sonderzeichen |
| [Permissions Boundary setzen](permissions-boundary-setzen.md) | permissions boundary, grenze, maximale rechte, delegieren, put-role-permissions-boundary, put-user-permissions-boundary, iam:PermissionsBoundary, implicit deny, no permissions boundary allows |
| [Rechte mit dem IAM Policy Simulator prüfen](policy-mit-simulator-pruefen.md) | policy simulator, simulate-principal-policy, simulate-custom-policy, allowed, implicitdeny, explicitdeny, rechte testen, berechtigung prüfen, least privilege, context keys, mfa, region |
| [Rechte über Tags geben (ABAC)](policy-mit-tags-abac.md) | abac, tags, aws:PrincipalTag, aws:ResourceTag, attribute based access control, team, nur eigene instanzen, start stop nach tag, dry-run, UnauthorizedOperation |
| [Nur eine Region erlauben](policy-nur-eine-region-erlauben.md) | aws:RequestedRegion, region sperren, deny, NotAction, nur eu-central-1, us-east-1, explicit deny, globale dienste, region einschränken |
| [Rolle für ein anderes Konto (Cross-Account)](rolle-fuer-anderes-konto.md) | cross account, anderes konto, trust policy, external id, sts:ExternalId, fremdes konto, partner, assume role, bucket in anderem konto |
| [Rolle für EC2 anlegen und als Instance Profile an die Instanz hängen](rolle-fuer-ec2-mit-instance-profile.md) | iam role, rolle, instance profile, instanzprofil, trust policy, assume role, ec2 rolle, ssm core, amazonssmmanagedinstancecore, associate-iam-instance-profile, unable to locate credentials, service role |
| [Rolle übernehmen (Assume Role)](rolle-uebernehmen-assume-role.md) | assume role, sts, switch role, rolle wechseln, trust policy, temporäre zugangsdaten, profil, source_profile, get-caller-identity, AccessDenied sts:AssumeRole, MaxSessionDuration |
| [Zugriffsschlüssel (Access Key) wechseln](zugriffsschluessel-wechseln.md) | access key, zugriffsschlüssel, rotieren, rotation, wechseln, deaktivieren, LimitExceeded, last used, schlüssel geleakt, create-access-key, update-access-key, delete-access-key |
