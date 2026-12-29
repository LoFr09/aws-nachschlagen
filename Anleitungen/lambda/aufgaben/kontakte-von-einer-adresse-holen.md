[Startseite](../../../README.md) · [Lambda](../README.md) · [Alle Anleitungen](../../README.md) · [Policys](../../../Policy/INDEX.md)

# Kontakte von einer Adresse holen

## Aufgabe
Öffne zuerst <https://jsonplaceholder.typicode.com/users/1> im Browser. So sehen die Daten aus.

Erstelle die Funktion `kontakte` (Python):

1. `{"id": 1}` ergibt `Leanne Graham;Sincere@april.biz;hildegard.org`
2. Ein `;` im Text wird zu `,`.
3. Gibt es die Nummer nicht, kommt `Unbekannt`.

## Lösung
Nimm den [Code zum Kopieren](../daten-von-einer-adresse-holen-code-zum-kopieren.md) und ändere die 5 Zeilen.

<details><summary>Zuerst selbst versuchen, dann aufklappen</summary>

```python
API      = "https://jsonplaceholder.typicode.com/users/"
FELDER   = ["name", "email", "website"]
TRENNER  = ";"
ERSATZ   = ","
NICHT_DA = "Unbekannt"
```

Der Rest bleibt gleich.

</details>

## Prüfen
Test mit `{"id": 1}` und `{"id": 999}`.

## Aufräumen
Funktion löschen.

---

**Dienst:** Lambda · **Stichwörter:** lambda, python, api, json, 404, text formatieren, übung code schreiben
