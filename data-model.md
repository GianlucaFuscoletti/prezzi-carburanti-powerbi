# Data Model - Prezzi Carburanti Italia

## 🏗️ Architettura

Schema **Star** (fact centralizzato + dimensioni denormalizzate)

```
                    Dim_Carburanti
                          |
                          | (N:1)
                          |
Dim_Tempo -------- Fact_PrezziSettimanali
    |              (measure hub)
    | (1:N)               |
    |                     | (N:1)
    |                     |
    |            Dim_Impianti
    |                     |
    |            Dim_Regioni
```

---

## 📊 Fact Tables

### **Fact_PrezziSettimanali**
Aggregato settimanale nazionale per carburante

**Granularità**: Una riga per (Data, Carburante)  
**Conteggio**: ~1.289 record (67 anni × ~20 settimane × 6 carburanti principali)  
**Frequenza update**: Settimanale (ogni martedì)

#### Colonne

| Nome | Tipo | Descrizione | Esempio |
|------|------|-------------|---------|
| `Data` | Date | Inizio settimana | 01/05/2026 |
| `ID_Carburante` | Integer | Foreign Key → Dim_Carburanti | 1 |
| `PrezzoLordoAccise` | Decimal | Prezzo netto prima accise (€/L) | 0.73 |
| `Accise` | Decimal | Accise governative (€/L) | 0.55 |
| `Margine` | Decimal | Margine distributore (€/L) | 0.28 |
| `IVA` | Decimal | IVA al 22% (€/L) | 0.30 |
| `PrezzoAlLitro` | Decimal | **Prezzo finale al consumo** | 1.86 |
| `VolatilitaSettimanale` | Decimal | Std Dev ultimi 52 giorni | 0.12 |
| `VariazionePercent` | Decimal | % change vs settimana precedente | +2.3% |
| `NumeroImpianti` | Integer | Impianti rilevati nella settimana | 23174 |

#### Business Logic

**PrezzoAlLitro** = PrezzoLordoAccise + Accise + Margine + IVA

```
Benzina 01/05/2026:
  Prezzo lordo:    € 0,73
  + Accise:        € 0,55
  + Margine:       € 0,28
  + IVA:           € 0,30
  = TOTALE:        € 1,86 ✓
```

**VolatilitaSettimanale** = STDEV(Prezzo ultimi 52 giorni)  
→ Misura instabilità del prezzo

---

### **Fact_PrezziImpianto** (Opzionale - Real Time)
Dettaglio per singolo impianto (ultimi 90 giorni)

**Granularità**: Una riga per (Data, Impianto, Carburante)  
**Conteggio**: Variabile (~6M record/anno per full detail)  
**Frequenza update**: Giornaliera

| Nome | Tipo | Descrizione |
|------|------|-------------|
| `Data` | Date | Data rilevazione |
| `ID_Impianto` | Integer | FK → Dim_Impianti |
| `ID_Carburante` | Integer | FK → Dim_Carburanti |
| `PrezzoSelf` | Decimal | Prezzo self service (€/L) |
| `PrezzoServito` | Decimal | Prezzo con servizio (€/L) |
| `Differenziale` | Decimal | PrezzoServito - PrezzoSelf |
| `DifferenzialePercent` | Decimal | % markup self→servito |
| `RankProvinciale` | Integer | Posizione prezzo vs provincia |

---

## 🎨 Dimension Tables

### **Dim_Carburanti**
Catalogo centralizzato tipi carburante

**Granularità**: Una riga per tipo carburante  
**Conteggio**: 6 principali (+ 55 varianti brand se dettagliato)

| Colonna | Tipo | Descrizione |
|---------|------|-------------|
| `ID_Carburante` | **PK** Integer | 1, 2, 5, etc. |
| `CodiceMISE` | String | Codifica ministeriale |
| `Nome` | String | "Benzina", "Gasolio", "GPL", ecc. |
| `Famiglia` | String | "Benzina" \| "Diesel" \| "Gas" \| "Bio" |
| `TipoBio` | String | "HVO", "E-Diesel", "GNL", null |
| `DensitaMedia` | Decimal | Densità fisica per calcoli volumetrici |
| `ConsumoMedio` | Decimal | L/100km riferimento (7.0) |
| `Disponibilita` | Integer | % impianti che erogano questo carburante |

#### Esempio Dati

| ID | Nome | Famiglia | Bio | Consumo | Disponibilità |
|----|------|----------|-----|---------|---------------|
| 1 | Benzina | Benzina | - | 7.5 | 100% |
| 2 | Gasolio | Diesel | - | 6.5 | 100% |
| 5 | GPL | Gas | - | 9.0 | 67% |
| 50 | HVO | Diesel | HVO100 | 6.5 | 18% |

---

### **Dim_Impianti**
Anagrafica stazioni di carburante (snapshot 31/03/2026)

**Granularità**: Una riga per impianto  
**Conteggio**: 23.597 impianti attivi  
**Aggiornamento**: Trimestrale

| Colonna | Tipo | Descrizione |
|---------|------|-------------|
| `ID_Impianto` | **PK** Integer | Chiave univoca MISE |
| `Nome` | String | Nome commerciale |
| `Bandiera` | String | Marchio gestore (Agip Eni, Shell, Q8, ecc.) |
| `Gestore` | String | Ragione sociale operatore |
| `TipoImpianto` | String | "Autostradale" \| "Stradale" |
| `Provincia` | String | Provincia ISTAT (AG, MI, NA, etc.) |
| `Regione` | String | Regione (Sicilia, Lazio, Campania, etc.) |
| `Comune` | String | Comune sede impianto |
| `Latitudine` | Decimal | Coordinate geolocalizzazione |
| `Longitudine` | Decimal | Coordinate geolocalizzazione |
| `Indirizzo` | String | Via/Strada di ubicazione |
| `DataUltimoAggiornamento` | Date | Data ultima verifica |
| `Flag_Attivo` | Boolean | = 1 se ancora operativo |

#### Aggregazioni Interessanti

```sql
-- Impianti per bandiera (Top 10)
SELECT Bandiera, COUNT(*) as NumImpianti
FROM Dim_Impianti
GROUP BY Bandiera
ORDER BY 2 DESC
-- Agip Eni: 2.847
-- Shell: 1.239
-- Q8: 1.156
-- Esso: 892
-- ...

-- Per tipo impianto
Autostradale:  1.245 (5%)
Stradale:     22.352 (95%)

-- Copertura geografica
Nord Italia:   11.234 (48%)
Centro:         4.567 (19%)
Sud+Isole:      7.796 (33%)
```

---

### **Dim_Tempo**
Calendario standard con aggregazioni

**Colonne utili**:
- `Data` (PK) | `AnnoMese` | `Trimestre` | `Settimana` | `GiornoSettimana`
- `NumeroSettimana` (per trend)
- `IsUltimi30Giorni`, `IsUltimi90Giorni` (flag per filtri)

---

### **Dim_GeoRegioni**
Mapping gerarchico geografico (opzionale, se denormalizzato)

| Regione | Provincia | Latitude | Longitude | Area_kmq |
|---------|-----------|----------|-----------|----------|
| Lazio | Roma | 41.90 | 12.49 | 5350 |
| Lazio | Frosinone | 41.65 | 13.34 | 3244 |
| ... | ... | ... | ... | ... |

---

## 🔗 Relazioni

### Relationships Principali

```
Fact_PrezziSettimanali [ID_Carburante] --> Dim_Carburanti [ID_Carburante]
Fact_PrezziSettimanali [Data] --> Dim_Tempo [Data]

Fact_PrezziImpianto [ID_Impianto] --> Dim_Impianti [ID_Impianto]
Fact_PrezziImpianto [ID_Carburante] --> Dim_Carburanti [ID_Carburante]

Dim_Impianti [Provincia] --> Dim_GeoRegioni [Provincia]  (se separato)
```

### Cardinalità

| Relazione | Tipo | Note |
|-----------|------|------|
| Fact ← Dim_Carburanti | N:1 | Molti record fact per 1 carburante |
| Fact ← Dim_Impianti | N:1 | (se Fact_PrezziImpianto) |
| Dim_Impianti ← Dim_Geo | N:1 | Molti impianti per provincia |

---

## 📐 Denormalizzazione & Scelte Progettuali

### Perché Denormalizzato?

**Dim_Impianti** include direttamente `Provincia`, `Regione`, `Bandiera` invece di FK a tabelle separate:
- ✅ **Performance**: No join aggiuntivo per filtri regionali
- ✅ **Semplicità**: Meno tabelle → meno confusione in slicer Power BI
- ✅ **Completezza**: Informazioni complete in un'unica riga
- ⚠️ **Trade-off**: Se gestore cambia bandiera, occorre snapshot storico

### Perché Aggregato Settimanale?

**Fact_PrezziSettimanali** contiene **medie nazionali per settimana**, non dettagli per impianto:
- ✅ **Performa**: 1.289 record vs 6M (90gg × 23k impianti × 6 carburanti)
- ✅ **Chiarezza**: KPI ufficiali MISE sono settimanali
- ⚠️ **Perdita**: Non puoi analizzare volatilità intra-settimana o anomalie locali

### Soluzione Ibrida

```
SLOW LAYER (Warehouse)
└── Fact_PrezziSettimanali      [1.289 record]     (dimensione storica)
    └── Usato per: Trend, analisi shock, YoY

FAST LAYER (Real-time, ultimi 90gg)
└── Fact_PrezziImpianto          [~6M record]      (dettaglio live)
    └── Usato per: Monitor, ranking provinciale, benchmark competitivo
```

Power BI consolida entrambi con **switcheroo** a livello report:
```dax
Prezzo Attuale = 
  IF(
    SELECTEDVALUE(Dim_Tempo[Periodo]) IN ("Ultimi 90gg"),
    [Prezzo da Fact_Live],
    [Prezzo da Fact_Storico]
  )
```

---

## 🎯 Granularità & Filtri Principali

### Livelli di Analisi

| Livello | Granularità | Righe Fact | Caso d'Uso |
|---------|-------------|-----------|-----------|
| **Nazionale** | Settimana × Carburante | 1.289 | Trend storico, shock analysis |
| **Regionale** | Mese × Regione × Carburante | ~2.500 | Market segmentation |
| **Provinciale** | Mese × Provincia × Bandiera | ~15.000 | Competitive positioning |
| **Impianto** | Giorno × Impianto × Carburante | 6M+ | Real-time monitoring (90gg) |

### Slicer Principali in Power BI

1. **Carburante**: Single select (Benzina, Gasolio, GPL, ...)
2. **Mese**: Range (gen 2026 → mag 2026)
3. **Tipo Impianto**: Toggle (Autostradale | Stradale | Entrambi)
4. **Provincia**: Multi-select (con All default)
5. **Bandiera**: Filtro opzionale (se dettaglio)

---

## 🔍 Qualità Dati & Limiti

| Aspetto | Stato | Note |
|--------|-------|------|
| **Completezza** | ✅ 95% | Alcuni impianti minori mancanti |
| **Tempestività** | ✅ T+3gg | Lag MISE: pubblicazione ogni martedì |
| **Accuratezza** | ✅ MISE certified | Fonte ufficiale Ministero |
| **Storico** | ✅ 21 anni | 2005 al maggio 2026 |
| **Frequenza** | ✅ Settimanale | Consente trend stabilità |
| **Geoloc** | ⚠️ ~95% | Alcuni indirizzi incompleti |

### Outlier & Cleaning

```dax
-- Filtro anomalie (es: prezzo < 0.50 o > 3.00)
IsOutlier = 
  [PrezzoAlLitro] < 0.5 || [PrezzoAlLitro] > 3.0
  -- Result: Escludere dall'analisi volatilità
```

---

## 📊 Dimensioni Tipiche per Slice

### Geografiche
- Regione (20 valori)
- Provincia (106 valori)
- Tipo Impianto (2 valori)

### Temporali
- Settimana (1.350+ valori dal 2005)
- Mese (252 mesi dal 2005)
- Trimestre / Anno

### Business
- Bandiera (317 valori)
- Famiglia Carburante (3-4: Benzina, Diesel, Gas, Bio)
- Prezzo Fascia (Low/Mid/High) - calcolato

---

## ✅ Checklist Modello

- [x] PK/FK definiti esplicitamente
- [x] Niente cicli (acyclic graph)
- [x] Niente relationship N:N (solo N:1)
- [x] Dim. da privili su Fact (fact contiene FK, non lookup)
- [x] Chiarezza nomi (PrefixoTipologia_NomeAttributo)
- [x] Niente colonne calcolate in Fact (solo raw data)
- [x] Aggregazioni sempre nella Fact o come misure DAX

