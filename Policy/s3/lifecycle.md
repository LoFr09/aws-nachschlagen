# Lifecycle

**Stichwörter:** s3, lifecycle, ablaufen, löschen nach tagen, glacier, transition, expiration, Lifecycle-Regel, JSON, CLI, Alte Dateien automatisch löschen (Lifecycle)

## Wofür

Objekte unter `logs/` nach 30 Tagen nach Glacier, nach 365 Tagen löschen.

## Vorlage

```json
{
  "Rules": [
    {
      "ID": "logs-aufraeumen",
      "Status": "Enabled",
      "Filter": {
        "Prefix": "logs/"
      },
      "Transitions": [
        {
          "Days": 30,
          "StorageClass": "GLACIER"
        }
      ],
      "Expiration": {
        "Days": 365
      }
    }
  ]
}
```

## Darauf achten

Keine Policy, sondern Bucket-Konfiguration: `aws s3api put-bucket-lifecycle-configuration --bucket BUCKET --lifecycle-configuration file://lifecycle.json`.

## Beispiel ausgefüllt

Gilt für `firma-reports/logs/…`.

Eingesetzt: Bucket `firma-reports`.

```json
{
  "Rules": [
    {
      "ID": "logs-aufraeumen",
      "Status": "Enabled",
      "Filter": {
        "Prefix": "logs/"
      },
      "Transitions": [
        {
          "Days": 30,
          "StorageClass": "GLACIER"
        }
      ],
      "Expiration": {
        "Days": 365
      }
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
