[Startseite](../../README.md) · [Route 53](README.md) · [Alle Anleitungen](../README.md) · [Policys](../../Policy/INDEX.md)

Springen: [Konsole](#schritte-in-der-konsole) · [CLI](#schritte-mit-der-cli) · [Prüfen](#prüfen-ob-es-geht) · [Fehler](#typische-fehler) · [Aufräumen](#aufräumen)

# DNS-Einträge verstehen und richtig eintragen (A, CNAME, MX, TXT, SPF, SRV)

**Dienst:** Route 53 · **Stichwörter:** route53, dns, a record, aaaa, cname, mx, txt, spf, dkim, dmarc, srv, caa, wildcard, record name, datensatzname, datensatz erstellen, subdomain in zone, changeresourcerecordsets, not authorized, nicht berechtigt, accessdenied, mail1, mail2, sip

## Ziel
Aus einem Satz in der Aufgabe den richtigen Eintrag machen: Name, Typ, Wert.

## Voraussetzungen
Die gehostete Zone besteht. Du weisst zwei Dinge:

- **Zone:** so heisst die gehostete Zone, hier `example.com`.
- **Domain:** um diesen Namen geht es in der Aufgabe, hier `gym.example.com`.

Die beiden sind **nicht immer gleich**. Schau das zuerst an.

## Schritte in der Konsole

### 1. Vorne ausrechnen
Nimm die Domain und streiche hinten die Zone weg. Was übrig bleibt, ist dein **Vorne**.

| Domain | Zone | Vorne |
|---|---|---|
| `gym.example.com` | `example.com` | `gym` |
| `example.com` | `example.com` | *(leer)* |

Schreib es auf. Du brauchst es in **jedem** Eintrag.

### 2. Datensatzname bilden
Hinter dem Feld steht grau `.example.com`. Das hängt Route 53 selbst an. Du schreibst nur, was davor kommt:

| Gesucht | Vorne ist `gym` | Vorne ist leer |
|---|---|---|
| die Domain selbst | `gym` | *(leer)* |
| `www.<Domain>` | `www.gym` | `www` |
| `mail1.<Domain>` | `mail1.gym` | `mail1` |
| `_sip._tcp.<Domain>` | `_sip._tcp.gym` | `_sip._tcp` |

**Kontrolle:** Feld plus grauer Teil laut lesen. Kommt genau der Name aus der Aufgabe heraus?

### 3. Typ wählen

| In der Aufgabe steht | Typ | Wert |
|---|---|---|
| Name zeigt auf eine IPv4-Adresse | A | `203.0.113.20` |
| Name zeigt auf eine IPv6-Adresse | AAAA | `2001:db8::20` |
| Name folgt immer einem anderen Namen | CNAME | `gym.example.com` |
| Mail **an** die Domain geht zu … | MX | `10 mail1.gym.example.com` |
| wer Mail **von** der Domain senden darf | TXT (SPF) | `"v=spf1 a:mail1.gym.example.com -all"` |
| ein Dienst sucht einen Text | TXT | `"nachweis=1234"` |
| Dienst mit Port, Priorität, Gewicht | SRV | `10 20 5060 sip.example.net` |
| wer Zertifikate ausstellen darf | CAA | `0 issue "amazon.com"` |

### 4. Wert eintragen
Im **Wert** steht ein Name immer **ganz**, also `mail1.gym.example.com`. Dort hängt Route 53 nichts an.

Merksatz: **Links kurz, rechts ganz.**

### 5. Speichern
1. Route 53 → **Gehostete Zonen** → Zone öffnen → **Datensatz erstellen**.
2. **Datensatzname**, **Datensatztyp**, **Wert** und **TTL** ausfüllen. **Alias** bleibt aus.
3. Für den nächsten Eintrag **Weiteren Datensatz hinzufügen**.
4. **Einträge erstellen**.

## Die Typen einzeln

**A und TTL:** Die TTL sagt, wie viele Sekunden sich andere die Antwort merken. «Höchstens eine Minute» heisst `60`.

**CNAME:** heisst «frag dort nach». Ändert die Adresse dort, stimmt es hier von selbst.
- Nie auf dem Namen der Zone selbst. Dort nimmst du A oder Alias.
- Hat ein Name einen CNAME, darf er keinen anderen Eintrag haben.
- Das Ziel ist die **Domain**, nicht die Zone: `gym.example.com`, nicht `example.com`.

**MX:** Zahl, Leerzeichen, Mailserver.
- Die **kleinere** Zahl kommt zuerst dran. `10` ist der erste Server, `20` der Ersatz.
- Beide Server stehen in **einem** MX-Eintrag, jeder auf einer eigenen Zeile.
- MX zeigt auf einen Namen, nie auf eine IP. Der Name braucht also noch einen A-Eintrag.

**TXT:** immer in Anführungszeichen.
- Pro Name gibt es nur **einen** TXT-Eintrag. Mehrere Texte kommen in denselben Eintrag, jeder auf eine eigene Zeile.
- Gibt es schon einen, öffnest du ihn mit **Datensatz bearbeiten** und fügst eine Zeile an.

**SPF:** ein TXT-Text, der mit `v=spf1` beginnt. Lies ihn von links nach rechts:

| Teil | Bedeutung |
|---|---|
| `v=spf1` | das ist ein SPF-Text |
| `a:mail1.gym.example.com` | die Adresse dieses Namens darf senden |
| `ip4:198.51.100.11` | diese Adresse darf senden |
| `mx` | alle Mailserver aus dem MX-Eintrag dürfen senden |
| `include:spf.example.net` | gilt auch, was dieser Anbieter erlaubt |
| `-all` | alle anderen: **abweisen** |
| `~all` | alle anderen: nur verdächtig, nicht abweisen |

Es darf pro Name nur einen Text mit `v=spf1` geben.

**SRV:** vier Teile mit Leerzeichen: Priorität, Gewicht, Port, Server. Der Name beginnt mit Dienst und Protokoll, beide mit Unterstrich: `_sip._tcp`.

## Schritte mit der CLI
Hier steht links der ganze Name, nicht nur der vordere Teil.
```bash
ZONE=example.com
D=gym.example.com
ZONE_ID=$(aws route53 list-hosted-zones-by-name --dns-name $ZONE \
  --query 'HostedZones[0].Id' --output text)

cat > records.json <<EOF
{"Changes":[
 {"Action":"UPSERT","ResourceRecordSet":{"Name":"$D","Type":"A","TTL":60,"ResourceRecords":[{"Value":"203.0.113.20"}]}},
 {"Action":"UPSERT","ResourceRecordSet":{"Name":"www.$D","Type":"CNAME","TTL":300,"ResourceRecords":[{"Value":"$D"}]}},
 {"Action":"UPSERT","ResourceRecordSet":{"Name":"mail1.$D","Type":"A","TTL":300,"ResourceRecords":[{"Value":"198.51.100.11"}]}},
 {"Action":"UPSERT","ResourceRecordSet":{"Name":"mail2.$D","Type":"A","TTL":300,"ResourceRecords":[{"Value":"198.51.100.12"}]}},
 {"Action":"UPSERT","ResourceRecordSet":{"Name":"$D","Type":"MX","TTL":300,"ResourceRecords":[{"Value":"10 mail1.$D"},{"Value":"20 mail2.$D"}]}},
 {"Action":"UPSERT","ResourceRecordSet":{"Name":"$D","Type":"TXT","TTL":300,"ResourceRecords":[{"Value":"\"v=spf1 a:mail1.$D a:mail2.$D -all\""},{"Value":"\"nachweis=1234\""}]}},
 {"Action":"UPSERT","ResourceRecordSet":{"Name":"_sip._tcp.$D","Type":"SRV","TTL":300,"ResourceRecords":[{"Value":"10 20 5060 sip.example.net"}]}}
]}
EOF
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID --change-batch file://records.json
```
`UPSERT` legt an oder ersetzt den ganzen Eintrag. Beim TXT also immer alle Texte mitgeben.

## Prüfen, ob es geht
Direkt einen Name Server der Zone fragen, dann stört kein Zwischenspeicher:
```bash
NS=$(aws route53 get-hosted-zone --id $ZONE_ID --query 'DelegationSet.NameServers[0]' --output text)
dig +short @$NS $D A                  # 203.0.113.20
dig +short @$NS www.$D CNAME          # gym.example.com.
dig +short @$NS $D MX                 # 10 mail1… und 20 mail2…
dig +short @$NS $D TXT                # beide Texte
dig +short @$NS _sip._tcp.$D SRV      # 10 20 5060 sip.example.net.
```
In der Konsole geht es mit **Datensatz testen**. Lies zum Schluss in der Liste jeden Namen ganz und vergleiche ihn mit der Aufgabe.

## Typische Fehler
- **«nicht berechtigt, route53:ChangeResourceRecordSets»** → zuerst den **Datensatznamen** ansehen. Darfst du nur unter `gym` anlegen, wird `_sip._tcp` abgelehnt und `_sip._tcp.gym` geht.
- `www` zeigt ins Leere → im CNAME steht die Zone statt der Domain.
- Name heisst `gym.example.com.example.com` → links stand der ganze Name statt nur der vordere Teil.
- «already exists» beim TXT oder MX → es gibt schon einen Eintrag mit diesem Namen und Typ. Bearbeiten und eine Zeile anfügen.
- Mail kommt nicht an, obwohl MX stimmt → A-Einträge für `mail1` und `mail2` fehlen.

## Aufräumen
Nur die eigenen Einträge löschen. **NS und SOA der Zone bleiben.**
```bash
sed 's/"UPSERT"/"DELETE"/g' records.json > records-delete.json
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID --change-batch file://records-delete.json
```

## Mehr dazu
Üben, von leicht zu schwer:
1. [Bäckerei: eigene Mailserver und Telefon](aufgaben/b-eintraege-unter-einer-subdomain.md)
2. [Praxis: Mail bei einem Anbieter](aufgaben/c-mail-beim-anbieter-spf-dkim-dmarc.md)
3. [Festival: IPv6, Wildcard, zwei Server, CAA](aufgaben/d-ipv6-wildcard-caa.md)
4. [Velokurier: sieben Fehler finden](aufgaben/e-fehler-in-dns-eintraegen-finden.md)

- AWS: [Unterstützte Eintragstypen](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/ResourceRecordTypes.html)
- AWS: [Alias oder CNAME](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-choosing-alias-non-alias.html)
- [SPF im Original (RFC 7208)](https://www.rfc-editor.org/rfc/rfc7208)
- [DNS löst nicht auf](fehlersuche-dns-loest-nicht-auf.md)
