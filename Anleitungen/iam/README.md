[Startseite](../../README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

# IAM

Wofür: wer darf was.

## Aufgaben

Zuerst selbst versuchen, dann die Lösung lesen.

| Aufgabe | Stichwörter |
|---|---|
| [«AccessDenied» beheben, ohne zu viel zu erlauben](aufgaben/accessdenied-beheben.md) | accessdenied, not authorized to perform, fehlersuche, explicit deny, implicit deny, bucket arn, objekt arn, least privilege, simulator, passrole |
| [Lambda schreibt Dateien in einen privaten S3-Bucket](../ablaeufe/lambda-schreibt-in-s3.md) | lambda, python, s3, putobject, ausführungsrolle, execution role, least privilege, reports, präfix, block public access, test event, accessdenied |

## Anleitungen

| Anleitung | Stichwörter |
|---|---|
| [IAM-Benutzer und Gruppe anlegen, Rechte über die Gruppe geben](benutzer-und-gruppe-anlegen.md) | iam user, benutzer, gruppe, user group, add-user-to-group, attach-group-policy, konsolenzugang, login profile, passwort, readonlyaccess, least privilege |
| [Eigene IAM-Policy anlegen, anhängen und ändern](eigene-policy-anlegen-und-anhaengen.md) | customer managed policy, eigene policy, create-policy, attach-role-policy, attach-group-policy, policy version, json editor, least privilege, resource arn, inline policy, put-role-policy |
| [MFA für einen IAM-Benutzer aktivieren und erzwingen](mfa-fuer-benutzer-aktivieren.md) | mfa, multi-factor authentication, zwei-faktor, virtual mfa, authenticator app, totp, enable-mfa-device, create-virtual-mfa-device, aws:multifactorauthpresent, nur mit mfa, security credentials |
| [Passwort-Richtlinie für IAM-Benutzer setzen](passwort-richtlinie-setzen.md) | password policy, passwort-richtlinie, kennwortrichtlinie, account settings, update-account-password-policy, mindestlänge, passwortablauf, max password age, password reuse, sonderzeichen |
| [Rechte mit dem IAM Policy Simulator prüfen](policy-mit-simulator-pruefen.md) | policy simulator, simulate-principal-policy, simulate-custom-policy, allowed, implicitdeny, explicitdeny, rechte testen, berechtigung prüfen, least privilege, context keys, mfa, region |
| [Rolle für EC2 anlegen und als Instance Profile an die Instanz hängen](rolle-fuer-ec2-mit-instance-profile.md) | iam role, rolle, instance profile, instanzprofil, trust policy, assume role, ec2 rolle, ssm core, amazonssmmanagedinstancecore, associate-iam-instance-profile, unable to locate credentials, service role |
