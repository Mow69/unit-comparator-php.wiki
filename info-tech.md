## Routes
- /filterUnits
-> route que le Front utilise pour récupérer les paires de données à convertir

- /convert
-> route pour que le Front utilise pour envoyer le nombre d'unités à convertir et récupérer le résultat du calcul
-> route pour que le Back utilise pour récupérer le nombre d'unités à convertir (voire la nature des unités à convertir et le sens de conversion) et envoyer le résultat du calcul

## Formats des données échangées entre Front et Back
### US1
/convert
F->B

```JavaScript

{
  valueToConvert: 4
}

```

B->F
```JavaScript

{
  result: 0,0005
}

```

### US2
/convert

Données à envoyer

```JavaScript
{
  inUnit: "m2",
  outUnit: "km2",
  valueToConvert: 5
}
```

Données retournées
```JavaScript
{
    "result": {
        "convertedValue": 0.8
    }
}
```


/filterUnits
```JavaScript
{
    "result": [
        {
            "inUnit": "m2",
            "outUnit": "hectare"
        },
        {
            "inUnit": "kW",
            "outUnit": "kgCo2"
        }
    ]
}
```