# Metriken senden

**Stichwörter:** cloudwatch, putmetricdata, metrik, monitoring, agent, CloudWatchAgentServerPolicy, Metriken, Darf eigene Messwerte senden

## Wofür

Erlaubt das Senden eigener Metriken.

## Vorlage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "cloudwatch:PutMetricData",
      "Resource": "*"
    }
  ]
}
```

## Darauf achten

`PutMetricData` kennt keine Ressourcen-Einschränkung. Für den CloudWatch Agent auf EC2 die verwaltete Policy `CloudWatchAgentServerPolicy` anhängen.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
