Simple cleaning messy order data with pandas
# Städa orderdata med pandas

Ett litet övningsprojekt där jag städar orderdata från en webbshop. Datan är påhittad.

## Problemet
Orderdatan hade tre fel som gjorde försäljningssiffrorna opålitliga:
- en order fanns med två gånger
- en order saknade belopp
- en order saknade stad

## Så gjorde jag
Jag skrev funktionen `clean_orders()`, som städar en kopia så att originaldatan är orörd:
- **Dubbletter** tas bort, så att ingen order räknas två gånger.
- **Ordrar utan belopp** tas bort, eftersom jag inte vill gissa försäljning.
- **Ordrar utan stad** behålls och märks "Okänd", eftersom beloppet fortfarande är giltigt.

## Resultat
Av 6 rader återstod 4 efter städningen.

| Stad | Försäljning (kr) |
|---|---|
| Malmö | 899 |
| Okänd | 640 |
| Stockholm | 450 |
| Göteborg | 120 |

## Verktyg
Python, pandas, Jupyter Notebook
