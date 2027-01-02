# Nur IP

**Stichwörter:** aws:sourceip, ip, firmennetz, notipaddress, deny, Alle, Dienste, Nur von bestimmten IP-Adressen erlaubt

## Wofür

Jede Aktion verbieten, wenn sie nicht aus einem bestimmten Netz kommt.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": "*",
      "Resource": "*",
      "Condition": {
        "NotIpAddress": {
          "aws:SourceIp": "IP-BEREICH"
        }
      }
    }
  ]
}
```

## Darauf achten

Trifft auch Aufrufe, die AWS-Dienste in deinem Namen machen. Oft mit `"Bool": {"aws:ViaAWSService": "false"}` ergänzt.

## Beispiel ausgefüllt

Nur aus `203.0.113.0/24`.

Eingesetzt: IP-Bereich `203.0.113.0/24`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": "*",
      "Resource": "*",
      "Condition": {
        "NotIpAddress": {
          "aws:SourceIp": "203.0.113.0/24"
        }
      }
    }
  ]
}
```

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
