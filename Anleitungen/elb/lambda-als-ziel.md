[Startseite](../../README.md) · [Elastic Load Balancing](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [Prüfen](#prüfen) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# Lambda-Funktion als Ziel hinter dem ALB

**Dienst:** Elastic Load Balancing · **Stichwörter:** lambda target group, target-type lambda, alb lambda, add-permission, elasticloadbalancing.amazonaws.com, 502 bad gateway, statusCode, isBase64Encoded, serverless

## Ziel
Eine Lambda-Funktion (Code ohne Server) beantwortet Anfragen an `/hallo`. Der Load Balancer leitet sie weiter.

## Voraussetzungen
[Load Balancer `web-alb`](alb-mit-target-group-anlegen.md) mit Listener (Eingang) auf Port 80.

**Code:**
```python
import json


def lambda_handler(event, context):
    return {
        "statusCode": 200,
        "isBase64Encoded": False,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps({"nachricht": "Hallo", "pfad": event["path"]}),
    }
```

## Schritte in der Konsole
1. Lambda → **Create function**: `alb-hallo`, Runtime **Python 3.14**, neue Rolle mit Grundrechten → **Create function**.
2. Code einfügen → **Deploy**.
3. EC2 → **Target Groups** (Zielliste) → **Create target group** → **Lambda function**, Name `lambda-tg` → **Next**.
4. `alb-hallo` wählen → **Create target group**. Das Aufrufrecht setzt die Konsole selbst.
5. **Load Balancers** → `web-alb` → `HTTP:80` anklicken → **Add rule**, Name `hallo`.
6. **Add condition** → **Path** `/hallo` → **Confirm**.
7. **Forward to target groups** → `lambda-tg`.
8. **Priority** `30` → **Next** → **Add rule**.

## Andere Werte in der Aufgabe?
| In der Aufgabe steht | Ändern |
|---|---|
| Webseite statt JSON | `Content-Type` `text/html`, bei `body` HTML-Text |
| alle Anfragen an Lambda | Standardregel auf `lambda-tg` stellen |
| zweite Funktion | zweite Target Group, eine pro Funktion |
| ohne Load Balancer | [Function URL](../lambda/function-url.md) |

## Prüfen
`http://DNS-NAME/hallo` zeigt `{"nachricht": "Hallo", "pfad": "/hallo"}`.

## Typische Fehler
- `502` → Fehler im Code oder falsche Antwort. `statusCode` ist eine Zahl, `body` ein Text. [Logs lesen](../lambda/test-event-und-logs-pruefen.md).
- Browser lädt eine Datei herunter → `Content-Type` fehlt.
- Normale Seite kommt → Path und Priorität prüfen.

## Aufräumen
Regel, Target Group, Funktion, Log Group, Rolle löschen. Der Load Balancer kostet weiter.

## Mehr dazu
[Load Balancer einfach erklärt](einfach-erklaert.md) · [AWS: Lambda als Ziel](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/lambda-functions.html)
