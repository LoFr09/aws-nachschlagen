# Service-linked Rollen (legt AWS selbst an)

**Stichwörter:** service-linked role, auto scaling, elb, load balancer, ecs, rds, AWSServiceRoleFor

## Wofür

Rollen, die du nicht selbst schreiben musst.

## Vorlage

| Dienst | Rolle |
|---|---|
| EC2 Auto Scaling | `AWSServiceRoleForAutoScaling` |
| Elastic Load Balancing | `AWSServiceRoleForElasticLoadBalancing` |
| ECS | `AWSServiceRoleForECS` |
| RDS | `AWSServiceRoleForRDS` |

Sie entstehen automatisch beim ersten Benutzen des Dienstes. Wenn eine Aufgabe nach einer Rolle für Auto Scaling oder den Load Balancer fragt, ist meist diese gemeint.

## Quelle zum Gegenprüfen

- Beispiele: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html
- Aktionen pro Dienst: https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html
