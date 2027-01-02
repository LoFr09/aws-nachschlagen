# Bedingungen (Condition)

**Stichwörter:** condition, bedingung, stringequals, stringlike, arnlike, arnequals, ipaddress, bool, numeric, date, ifexists, forallvalues, foranyvalue, Condition-Operatoren, Bedingungen in einer Policy (Condition)

## Wofür

Welcher Operator für welchen Vergleich.

## Vorlage

| Operator | Wofür | Beispiel |
|---|---|---|
| `StringEquals` / `StringNotEquals` | genauer Text | `"aws:RequestedRegion": "REGION"` |
| `StringLike` / `StringNotLike` | Text mit `*` und `?` | `"s3:prefix": "home/*"` |
| `ArnEquals` / `ArnLike` | ARNs vergleichen | `"aws:SourceArn": "arn:aws:s3:::BUCKET"` |
| `IpAddress` / `NotIpAddress` | IP oder CIDR | `"aws:SourceIp": "IP-BEREICH"` |
| `Bool` | true/false | `"aws:SecureTransport": "false"` |
| `NumericLessThan` usw. | Zahlen | `"s3:max-keys": "10"` |
| `DateGreaterThan` usw. | Zeitpunkt | `"aws:CurrentTime": "2027-03-13T00:00:00Z"` |
| `...IfExists` | Bedingung nur prüfen, wenn der Schlüssel da ist | `StringEqualsIfExists` |
| `ForAllValues:` / `ForAnyValue:` | Schlüssel mit mehreren Werten | `ForAllValues:StringEquals` |
| `Null` | Schlüssel vorhanden oder nicht | `"aws:TokenIssueTime": "true"` |

Mehrere Schlüssel in einer Condition: alle müssen zutreffen (UND). Mehrere Werte bei einem Schlüssel: einer genügt (ODER).

## Darauf achten

Gross-/Kleinschreibung: Schlüsselnamen sind egal, Werte bei `StringEquals` nicht.

## Beispiel ausgefüllt

Eingesetzt: Region `eu-central-1`, Bucket `firma-reports`, IP-Bereich `203.0.113.0/24`.

| Operator | Wofür | Beispiel |
|---|---|---|
| `StringEquals` / `StringNotEquals` | genauer Text | `"aws:RequestedRegion": "eu-central-1"` |
| `StringLike` / `StringNotLike` | Text mit `*` und `?` | `"s3:prefix": "home/*"` |
| `ArnEquals` / `ArnLike` | ARNs vergleichen | `"aws:SourceArn": "arn:aws:s3:::firma-reports"` |
| `IpAddress` / `NotIpAddress` | IP oder CIDR | `"aws:SourceIp": "203.0.113.0/24"` |
| `Bool` | true/false | `"aws:SecureTransport": "false"` |
| `NumericLessThan` usw. | Zahlen | `"s3:max-keys": "10"` |
| `DateGreaterThan` usw. | Zeitpunkt | `"aws:CurrentTime": "2027-03-13T00:00:00Z"` |
| `...IfExists` | Bedingung nur prüfen, wenn der Schlüssel da ist | `StringEqualsIfExists` |
| `ForAllValues:` / `ForAnyValue:` | Schlüssel mit mehreren Werten | `ForAllValues:StringEquals` |
| `Null` | Schlüssel vorhanden oder nicht | `"aws:TokenIssueTime": "true"` |

Mehrere Schlüssel in einer Condition: alle müssen zutreffen (UND). Mehrere Werte bei einem Schlüssel: einer genügt (ODER).

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
