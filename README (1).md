# Prezzi dei carburanti in Italia, 2018-2026

Analisi dei prezzi alla pompa su open data del Ministero delle Imprese e del Made in Italy (MIMIT), con modello dati e misure DAX in Power BI e una versione web interattiva.

**[Apri la dashboard interattiva](https://gianlucafuscoletti.github.io/prezzi-carburanti-powerbi/)**

[![Scomposizione dell'aumento del gasolio tra febbraio e aprile 2026](./anteprima.png)](https://gianlucafuscoletti.github.io/prezzi-carburanti-powerbi/)

## Cosa emerge

- **Gasolio: +45 centesimi al litro in 7 settimane** (da 1,70 € del 23 febbraio a 2,15 € del 13 aprile 2026). Il prezzo industriale è salito di 57 centesimi e l'IVA di 8. Il taglio delle accise ne ha compensati 20.
- **Benzina: +13 centesimi** nello stesso periodo: +31 di prezzo industriale, −20 di accise, +2 di IVA.
- **Regioni:** a marzo 2026 la benzina self sulla rete stradale costava di più in Calabria e di meno nelle Marche. La differenza è di circa 5 centesimi al litro.

## Controlli sui dati

- **Valore anomalo decisivo:** un impianto in provincia di Teramo risultava a 1.820 €/litro. Bastava quel dato a rendere l'Abruzzo la regione più cara per la benzina self di marzo. Senza, è tra le più economiche.
- **Medie incoerenti:** per il gasolio, il 2 settembre 2019 e il 12 ottobre 2020 risulta 1,00 €, ma le componenti sommano 1,46 € e 1,27 €. È stata usata la somma.
- **Duplicati:** i file giornalieri ripetono lo stesso prezzo finché non cambia. Circa il 40% delle righe usate nella versione web era duplicato ed è stato eliminato.

## Dati

| Fonte | Contenuto | Periodo | Righe |
|---|---|---|---|
| Medie nazionali settimanali | Prezzo industriale, accise, IVA e prezzo finale di benzina, gasolio e GPL | gen 2018 - 27 apr 2026 | 1.290 |
| Prezzi comunicati dagli impianti | Prezzo per impianto, carburante e modalità self o servito | 1° trimestre 2026 | circa 8,3 milioni |
| Anagrafica impianti | Bandiera, tipo, comune, provincia e coordinate | 31 mar 2026 | 23.629 |

L'anagrafica comprende 23.174 impianti stradali e 455 autostradali.

## Contenuto del repository

- [`index.html`](./index.html): dashboard web, senza dipendenze esterne
- [`data-model.md`](./data-model.md): tabelle e relazioni del modello Power BI
- [`misure-principali.dax`](./misure-principali.dax): misure principali

## Limiti

- I dati sono una fotografia al 27 aprile 2026, non un aggiornamento in tempo reale.
- Le medie per regione e bandiera sono medie semplici dei prezzi comunicati, non pesate sui litri venduti.
- La versione web comprende solo i carburanti standard.
- Le medie settimanali sono arrotondate al centesimo: non bastano per misurare con precisione l'asimmetria tra salite e discese dei prezzi.

## Autore

Gianluca Fuscoletti, controllo di gestione e business intelligence. [LinkedIn](https://www.linkedin.com/in/gianluca-fuscoletti-34092051/)

Fonte dei dati: MIMIT, open data sui prezzi dei carburanti. Elaborazione propria.
