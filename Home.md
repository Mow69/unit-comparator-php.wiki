# Welcome to the unit-comparator-php wiki!

## Pourquoi ? 
[[voir nos motivations|why]]


 ## Comment (contribuer) ?
[[Regle de Dev|dev-conventions]]

##Routes
- /filterUnits
-> route que le Front utilise pour récupérer les paires de données à convertir

- /convert
-> route pour que le Front utilise pour envoyer le nombre d'unités à convertir et récupérer le résultat du calcul
-> route pour que le Back utilise pour récupérer le nombre d'unités à convertir (voire la nature des unités à convertir et le sens de conversion) et envoyer le résultat du calcul

##Formats des données échangées entre Front et Back
### US1
/convert
F->B

```

{
  valueToConvert: 4
}

```

B->F
```

{
  result: 0,0005
}

```

### US2
/convert

```
Données à envoyer
{
  inUnit: "m2",
  outUnit: "km2",
  valueToConvert: 5
}
```

```
Données retournées
{
    "result": {
        "convertedValue": 0.8
    }
}
```


/filterUnits
```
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
