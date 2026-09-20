# Monitoraggio Prezzi Carburanti Italia 2005-2026

Portfolio project: **Financial Analytics & Regional Market Monitoring**

## 📊 Progetto

Dashboard di analisi storica e in tempo reale dei prezzi carburanti in Italia con focus su:
- **Volatilità storica** e correlazione con shock geopolitici globali (COVID-19, Invasione Ucraina, Conflitto Medio Oriente)
- **Pricing Strategy**: differenziali Self Service vs Servito, posizionamento competitivo per bandiera
- **Geographic Pricing**: analisi provinciale e regionale, identificazione mercati high/low cost
- **Inventory Economics**: stima annuale del costo carburante per flotte aziendali

**Dataset**: 23.597 impianti tracciati settimanalmente dal 2005 al maggio 2026

---

## 📈 KPI Principali

| Metrica | Descrizione | Business Use |
|---------|-------------|--------------|
| **Media Nazionale** | Prezzo medio ponderato Self + Servito | Benchmark interno |
| **Differenziale Self-Servito** | Gap di prezzo tra canali | Pricing elasticity |
| **Regione + Cara** | Provincia con costo massimo | Market segmentation |
| **Regione + Economica** | Provincia con costo minimo | Sourcing optimization |
| **Shock Impact** | Variazione settimanale attorno a eventi | Scenario modeling |
| **Annualized Cost per km** | Stima costo annuale (10.000 km) | Fleet cost control |

---

## 🗂️ Struttura Dataset

### 1. **prezzi_carburanti.csv**
Dati settimanali dal 2005 al maggio 2026
- `Data`: Data di rilevazione (dd/mm/yyyy)
- `CodiceCarburante`: Codice numerico (1=Benzina, 2=Gasolio, 5=GPL)
- `Carburante`: Tipo (Benzina, Gasolio, GPL, GNL, Metano, HVO)
- `Accise`: Componente accise (€/L)
- `Margine`: Margine distributore (€/L)
- `IVA`: Componente IVA (€/L)
- `PrezzoAlLitro`: Prezzo al consumo finale (€/L)

**Granularità**: 1 riga per carburante per settimana → ~67.000 record storici

### 2. **anagrafica_impianti.csv**
Snapshot al 31 marzo 2026
- `idImpianto`: Chiave univoca
- `Bandiera`: Brand petrolifero (Agip Eni, Shell, Q8, Esso, ecc.) - **317 bandiere diverse**
- `Tipo Impianto`: Autostradale | Stradale
- `Provincia`: 106 province italiane
- `Geolocalizzazione`: Latitudine/Longitudine
- **Conteggio**: 23.597 impianti attivi

### 3. **tipi_carburante.xlsx**
Mapping descrittivo carburanti (55 varianti)
- Benzina (standard, 98, 100, varianti premium)
- Diesel (standard, HVO, varianti artico/alpino)
- GPL, GNL, Metano
- Combustibili bio (HVO/E-Diesel)

---

## 📊 Modello Dati Power BI

```
Fact_PrezziSettimanali (1.289 righe × 1.000+ settimane)
├── Data (settimana di rilevazione)
├── ID_Carburante → Dim_Carburanti
└── Misure:
    ├── Prezzo Medio Nazionale
    ├── Prezzo Min/Max
    ├── Volatilità (StdDev 52w)
    └── YoY Change

Fact_PrezziImpianto (variabile - ultimi 90 giorni)
├── ID_Impianto → Dim_Impianti
├── ID_Carburante → Dim_Carburanti
├── Data
└── Misure:
    ├── Prezzo Self
    ├── Prezzo Servito
    ├── Differenziale
    └── Rank Provinciale

Dim_Impianti (23.597 righe)
├── ID_Impianto (PK)
├── Provincia
├── Regione
├── Bandiera
├── Tipo Impianto
├── Geolocalizzazione
└── Gestore

Dim_Carburanti (6 tipi principali)
├── Codice
├── Nome
├── Tipo (Benzina/Diesel/Gas)
└── Bio-content
```

---

## 🔢 Principali Misure DAX

### Price Tracking
```dax
Prezzo Medio Nazionale = 
  AVERAGEX(
    FILTER('Fact_Prezzi', [Data] = MAX([Data])),
    [PrezzoAlLitro]
  )

Variazione YoY = 
  DIVIDE(
    [Prezzo Attuale] - [Prezzo 52w Indietro],
    [Prezzo 52w Indietro]
  )
```

### Regional Analysis
```dax
Regione Più Cara = 
  TOPN(1,
    VALUES(Dim_Impianti[Provincia]),
    [Prezzo Medio]
  )

Differenziale Self vs Servito = 
  [Prezzo Medio Servito] - [Prezzo Medio Self]
```

### Impact Assessment
```dax
Giorni Post Shock = 
  CALCULATE(
    COUNTA([Data]),
    FILTER(
      ALL(Dim_Tempo),
      [Data] > DATE(2022,2,24) && [Data] < DATE(2022,5,31)
    )
  )
```

### Fleet Economics
```dax
Costo Annuale 10000km = 
  [Prezzo Medio Nazionale] * (10000 / 7) // Consumo medio 7 L/100km
```

---

## 📱 Dashboard Pages

### Pagina 1: **Evoluzione Storica & Shock**
- Timeline 2020-2026 con annotazioni di eventi geopolitici
- KPI: min/max/current per carburante selezionato
- Variazione % a 5 anni

### Pagina 2: **Monitor 2026**
- KPI attuali (ultimi 90 giorni)
- Slicer: Mese | Carburante | Tipo Impianto (Autostradale/Stradale)
- Differenziali regionali e provinciali

### Pagina 3: **Dettaglio Bandiere & Province**
- Tabella competitiva: bandiera × Self/Servito × provincia
- Stima annuale costo gestione flotta
- Ranking impianti per competitività

---

## 🎯 Business Insights (dal Report)

1. **Volatilità Estrema**: Benzina da €1,36 (maggio 2020) a picco (marzo 2022)
2. **Shock Geopolitico**: Impatto immediato su Benzina > GPL > Diesel
3. **Self Service Premium**: ~7,5% gap fra Self (€1,78) e Servito (€1,91) ad aprile 2026
4. **Mercati Segmentati**: Abruzzo (più caro) vs Marche (più economica) - delta ~5-8%
5. **Impianti Tracciati**: 23.174 stazioni di rifornimento monitorate in tempo reale

---

## 🛠️ Come Usare

### Per consultare il Report
1. Scarica `prezzi_benzina_1q2026.pbix`
2. Apri in Power BI Desktop
3. Usa i filtri per navigare storici | live data | comparativi

### Per integrare i dati
- CSV disponibili in `/data/` per integrazione con pipeline di business
- Aggiornamenti settimanali dalla fonte MISE

### Per replicare il modello
Vedi `/docs/data-model.md` e `/dax/misure-principali.dax`

---

## 📚 Documentazione

- **[Data Model](./docs/data-model.md)** - Relazioni e logica di business
- **[DAX Library](./dax/misure-principali.dax)** - Misure riutilizzabili
- **[Methodology](./docs/metodologia.md)** - Scelte progettuali e limiti

---

## 🌐 Demo Interattiva

[📊 Visualizza Dashboard Live (HTML)](./demo/index.html)

---

## 📊 Stats Dataset

| Dimensione | Valore |
|-----------|--------|
| Impianti tracciati | 23.597 |
| Province coperte | 106 |
| Bandiere (gestori) | 317 |
| Carburanti tipo | 6 principali (55 varianti) |
| Storico prezzi | 2005-2026 (21 anni) |
| Granularità | Settimanale |
| Record storici | ~67.000 |
| Aggiornamento | Settimanale (MISE) |

---

## 💼 Business Context

**Caso di Uso**: Controllership & Financial Planning

Questo progetto dimostra:
- ✅ Modellazione dati complessa (fact + dim denormalizzate)
- ✅ DAX avanzato (iterators, time intelligence, ranking)
- ✅ Analisi causale (correlazione shock geopolitici ↔ prezzi)
- ✅ Geographic analytics (mapping provinciale)
- ✅ Scenario modeling (fleet cost forecasting)
- ✅ Executive dashboard (KPI + narrative)

**Target**: Finance Controller, FP&A Analyst, Risk Manager

---

## 📄 License

Dataset: Fonte pubblica MISE (Ministero della Transizione Ecologica)  
Dashboard: Portfolio personale

---

**Created**: Maggio 2026  
**Data as of**: 01 maggio 2026  
**Next Update**: Settimanale
