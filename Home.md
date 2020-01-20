# Welcome to the unit-comparator-php wiki!

## Pourquoi ? 
[[voir nos motivations|why]]


 ## Comment (contribuer) ?
[[Regle de Dev|dev-conventions]]

##Routes
- /filterUnits
-> route que le Front utilise pour récupérer les paires de données à convertir

- /convert
-> route pour que le Front utilise pour envoyer le nombre d'unités à convertir

##Formats des données échangées entre Front et Back
### ## US1
/convert
F->B
{
  valueToConvert: 4
}

B->F
{
  result: 0,0005
}

### US2
/convert
{
  inUnit: "m2",
  outUnit: "km2",
  valueToConvert: 5
}

/filterUnits
{
  [
    {
      inUnit: "m2",
      outUnit: "km2"
    },
    {
      inUnit: "CO2",
      outUnit: "kWh"
    },
    ...
  ]
}

