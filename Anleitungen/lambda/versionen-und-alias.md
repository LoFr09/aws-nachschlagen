[Startseite](../../README.md) · [Lambda](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Version veröffentlichen und Alias darauf zeigen lassen

**Dienst:** Lambda · **Stichwörter:** lambda, version, alias, publish-version, create-alias, update-alias, $LATEST, qualifier, weighted alias, routing-config, canary, rollback, traffic aufteilen

## Ziel
Der Alias `live` zeigt auf eine feste Version von `report-schreiber`. Eine neue Version bekommt zuerst 10 % der Aufrufe, dann alle.

## Voraussetzungen
Funktion existiert: [Funktion mit eigener Rolle erstellen](funktion-mit-eigener-rolle-erstellen.md).

## Schritte in der Konsole
1. Lambda → `report-schreiber` → Tab **Versions** → **Publish new version** → **Publish**. Das ist die alte Version.
2. Tab **Aliases** → **Create alias** → Name `live`, Version = diese Nummer → **Save**.
3. Tab **Code** → Code ändern → **Deploy**.
4. Tab **Versions** → **Publish new version** → **Publish**.
5. Alias `live` bearbeiten → **Weighted alias** aufklappen → **Additional version** = neue Nummer, **Weight** `10` → **Save**.
6. Läuft es gut: Alias bearbeiten → **Version** = neue Nummer, Additional version entfernen → **Save**.

## Schritte mit der CLI
```bash
export AWS_REGION=eu-central-1
FUNKTION=report-schreiber

# 1. Ersten Stand hochladen und als Version einfrieren
cat > lambda_function.py <<'EOF'
def lambda_handler(event, context):
    return {"stand": "alt", "version": context.function_version}
EOF
rm -f funktion.zip && zip funktion.zip lambda_function.py
aws lambda update-function-code --function-name $FUNKTION --zip-file fileb://funktion.zip
aws lambda wait function-updated-v2 --function-name $FUNKTION
ALT=$(aws lambda publish-version --function-name $FUNKTION --query Version --output text)

# 2. Alias auf diese Version
aws lambda create-alias --function-name $FUNKTION --name live --function-version $ALT

# 3. Neuen Stand hochladen und einfrieren
sed -i 's/"alt"/"neu"/' lambda_function.py
rm -f funktion.zip && zip funktion.zip lambda_function.py
aws lambda update-function-code --function-name $FUNKTION --zip-file fileb://funktion.zip
aws lambda wait function-updated-v2 --function-name $FUNKTION
NEU=$(aws lambda publish-version --function-name $FUNKTION --query Version --output text)
echo "alt=$ALT neu=$NEU"

# 4. 10 % der Aufrufe auf die neue Version
aws lambda update-alias --function-name $FUNKTION --name live \
  --routing-config "{\"AdditionalVersionWeights\":{\"$NEU\":0.1}}"
for i in $(seq 20); do
  aws lambda invoke --function-name $FUNKTION --qualifier live \
    --query ExecutedVersion --output text antwort.json
done

# 5. Alles auf die neue Version
aws lambda update-alias --function-name $FUNKTION --name live \
  --function-version $NEU --routing-config '{"AdditionalVersionWeights":{}}'
```
In Schritt 4 erscheint die neue Nummer nur ab und zu. Zurück auf die alte Version: Schritt 5 mit `$ALT` statt `$NEU`.

Trigger auf den Alias legen: `report-schreiber:live` statt `report-schreiber` angeben. Bei `aws lambda add-permission` zusätzlich `--qualifier live`.

## Prüfen, ob es geht
```bash
aws lambda get-alias --function-name $FUNKTION --name live
aws lambda invoke --function-name $FUNKTION --qualifier live antwort.json
cat antwort.json
```
Erwartet: `FunctionVersion` ist die neue Nummer, `invoke` meldet dieselbe Nummer bei `ExecutedVersion`, in `antwort.json` steht `"stand": "neu"`.

## Typische Fehler
- Es kommt keine neue Versionsnummer → zuerst Code oder Einstellung ändern, sonst gibt es nichts zu veröffentlichen.
- Gewichtung wird abgelehnt → beide Seiten müssen veröffentlichte Versionen sein (nicht `$LATEST`), mit gleicher Rolle und gleicher DLQ.
- API Gateway oder S3 darf den Alias nicht aufrufen → `add-permission` mit `--qualifier live` wiederholen.
- Es läuft anderer Code als erwartet → Aufruf ohne Alias nimmt `$LATEST`, also `report-schreiber:live` aufrufen.

## Aufräumen
```bash
aws lambda delete-alias --function-name $FUNKTION --name live
aws lambda delete-function --function-name $FUNKTION --qualifier $ALT
aws lambda delete-function --function-name $FUNKTION --qualifier $NEU
```
Ohne `--qualifier` löscht der Befehl die ganze Funktion.

## Mehr dazu
- [AWS: Versionen](https://docs.aws.amazon.com/lambda/latest/dg/configuration-versions.html)
- [AWS: Alias mit Gewichtung](https://docs.aws.amazon.com/lambda/latest/dg/configuring-alias-routing.html)
- [Reserved und Provisioned Concurrency](reserved-und-provisioned-concurrency.md)
