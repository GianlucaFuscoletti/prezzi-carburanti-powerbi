# Modello dati Power BI

Due tabelle dei fatti con granularità diversa, collegate a un calendario e a una dimensione carburante comuni.

## Tabelle dei fatti

| Tabella | Granularità | Righe | Campi principali |
|---|---|---|---|
| Prezzi settimanali | Settimana, carburante | 1.290 | Data rilevazione, netto, accisa, IVA, prezzo |
| Storico prezzi | Impianto, carburante, modalità, data comunicazione | circa 8,3 milioni | idImpianto, descCarburante, prezzo, isSelf, dtComu |

Nella serie settimanale vale: **prezzo = netto + accisa + IVA**. Il netto (prezzo industriale) comprende prodotto, distribuzione e margini. L'identità serve anche come controllo di qualità.

## Dimensioni

| Tabella | Righe | Uso |
|---|---|---|
| Calendario | 2.922 | Date dal 2019 al 2026 |
| Tipi di carburante | 54 | Raggruppa le descrizioni commerciali in 6 categorie |
| Anagrafica impianti | 23.629 | Bandiera, tipo, indirizzo, provincia, coordinate |
| Province | 107 | Provincia, regione, area geografica |
| Compagnia petrolifera | 317 | Bandiera |
| Tipo di impianto | 2 | Stradale, autostradale |
| Servito/self | 2 | Modalità di vendita |
| Eventi | 5 | Eventi annotati sulla serie storica |
| Km annui | 46 | Parametro per la stima di spesa |

## Relazioni principali

```
Prezzi settimanali  N:1  Calendario
Prezzi settimanali  N:1  Tipi di carburante
Storico prezzi      N:1  Calendario
Storico prezzi      N:1  Tipi di carburante
Storico prezzi      N:1  Servito/self
Storico prezzi      N:1  Impianto  1:1  Anagrafica impianti
Anagrafica impianti N:1  Province
Anagrafica impianti N:1  Compagnia petrolifera
Anagrafica impianti N:1  Tipo di impianto
```
