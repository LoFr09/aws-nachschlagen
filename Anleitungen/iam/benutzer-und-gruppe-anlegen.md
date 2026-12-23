[Startseite](../../README.md) · [IAM](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# IAM-Benutzer und Gruppe anlegen, Rechte über die Gruppe geben

**Dienst:** IAM · **Stichwörter:** iam user, benutzer, gruppe, user group, add-user-to-group, attach-group-policy, konsolenzugang, login profile, passwort, readonlyaccess, least privilege

## Ziel

Einen IAM-Benutzer mit Konsolenzugang anlegen und ihm die Rechte über eine Gruppe geben, nicht direkt am Benutzer.

## Voraussetzungen

Die Policy, die die Gruppe bekommen soll, existiert schon (AWS managed oder eigene, siehe [eigene-policy-anlegen-und-anhaengen.md](eigene-policy-anlegen-und-anhaengen.md)). Wenn eine Passwort-Richtlinie gefordert ist, zuerst diese setzen: [passwort-richtlinie-setzen.md](passwort-richtlinie-setzen.md).

## Schritte in der Konsole

1. IAM öffnen, links **User groups**, neue Gruppe anlegen.
2. Gruppenname eintragen, z. B. `entwickler`. Unten die Policy ankreuzen, die die Gruppe bekommen soll, und die Gruppe erstellen. Später ergänzen: Gruppe öffnen, Reiter **Permissions**, **Add permissions**.
3. Links **Users**, dann **Create user**.
4. **User name**: z. B. `dev-benutzer1`.
5. Wenn der Benutzer sich in der Konsole anmelden soll: die Option für den Konsolenzugang ankreuzen. Passwort automatisch erzeugen lassen und **User must create a new password at next sign-in (recommended)** angekreuzt lassen.
6. **Next**. Bei den Berechtigungen die Option wählen, den Benutzer einer Gruppe hinzuzufügen, und die Gruppe `entwickler` ankreuzen.
7. **Next**, prüfen, **Create user**. Das erzeugte Passwort wird nur auf dieser Seite angezeigt.

## Schritte mit der CLI

```bash
# 1. Gruppe anlegen
aws iam create-group --group-name entwickler

# 2. Policy an die Gruppe haengen (hier eine AWS managed Policy als Beispiel)
aws iam attach-group-policy \
  --group-name entwickler \
  --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess

# 3. Benutzer anlegen
aws iam create-user --user-name dev-benutzer1

# 4. Benutzer in die Gruppe
aws iam add-user-to-group --group-name entwickler --user-name dev-benutzer1

# 5. Konsolenpasswort setzen. Passwort verdeckt einlesen, damit es nicht in der History steht.
read -s -p "Passwort: " PW; echo
aws iam create-login-profile \
  --user-name dev-benutzer1 \
  --password "$PW" \
  --password-reset-required
unset PW
```

Access Keys nur anlegen, wenn die Aufgabe es ausdrücklich verlangt. Für Programme auf EC2 oder Lambda nimmt man eine Rolle: [rolle-fuer-ec2-mit-instance-profile.md](rolle-fuer-ec2-mit-instance-profile.md).

## Prüfen, ob es geht

```bash
# Ist der Benutzer in der Gruppe?
aws iam list-groups-for-user --user-name dev-benutzer1 --query 'Groups[].GroupName'
# erwartet: [ "entwickler" ]

# Welche Policys hat die Gruppe?
aws iam list-attached-group-policies --group-name entwickler
# erwartet: ReadOnlyAccess in AttachedPolicies

# Hat der Benutzer selbst keine direkten Policys? (Least Privilege ueber Gruppen)
aws iam list-attached-user-policies --user-name dev-benutzer1
# erwartet: leere Liste
```

Was der Benutzer wirklich darf, prüfst du mit dem Policy Simulator: [policy-mit-simulator-pruefen.md](policy-mit-simulator-pruefen.md).

## Typische Fehler

- Benutzer hat keine Rechte → Policy wurde an den Benutzer statt an die Gruppe gehängt, oder gar nicht → in der Gruppe nachsehen, ob die Policy dort hängt.
- `create-login-profile` scheitert mit einer Meldung zur Passwort-Richtlinie → Passwort erfüllt die Passwort-Richtlinie des Kontos nicht → längeres Passwort mit allen geforderten Zeichenarten.
- Bewertung zieht ab, weil `AdministratorAccess` oder `PowerUserAccess` vergeben wurde → nur die Rechte geben, die die Aufgabe nennt.
- Name mit Leerzeichen oder ohne vorgegebenes Präfix → Namen genau aus der Aufgabe übernehmen.

## Aufräumen

Ein Benutzer lässt sich per CLI erst löschen, wenn alles an ihm entfernt ist. Reihenfolge:

```bash
aws iam delete-login-profile --user-name dev-benutzer1
aws iam remove-user-from-group --group-name entwickler --user-name dev-benutzer1
aws iam delete-user --user-name dev-benutzer1
aws iam detach-group-policy --group-name entwickler --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
aws iam delete-group --group-name entwickler
```

Hat der Benutzer Access Keys, MFA-Geräte oder Inline-Policys, müssen die vorher auch weg (`delete-access-key`, `deactivate-mfa-device`, `delete-user-policy`). In der Konsole erledigt **Delete** das in einem Schritt.

## Passende Policys

- [../../Policy/grundlagen/policy-aufbau.md](../../Policy/grundlagen/policy-aufbau.md)
- [../../Policy/grundlagen/verwaltete-policys.md](../../Policy/grundlagen/verwaltete-policys.md)
- [../../Policy/iam/iam-eigenes-passwort.md](../../Policy/iam/iam-eigenes-passwort.md)
- [../../Policy/iam/iam-user-sich-selbst.md](../../Policy/iam/iam-user-sich-selbst.md)
- [../../Policy/iam/admin-ausser-iam.md](../../Policy/iam/admin-ausser-iam.md)
