# 🌎 Earthquakes in Peru (1960–2025)

Exploratory analysis of the official seismic catalog of the **Instituto Geofísico del Perú (IGP)**: 24,281 earthquakes recorded over 65 years.
**Tools:** Excel (Power Query, PivotTables) · Python (pandas, matplotlib) · Tableau Public

👉 **[Interactive map on Tableau Public](https://public.tableau.com/app/profile/victor.documet/viz/SismosenPeru1960-2025/Mapadesismos?publish=yes)**

![Map](images/05_mapa.png)

## 📊 Key findings
- Earthquakes get **deeper from the coast toward the Amazon**, tracing the Nazca plate as it sinks beneath South America.
- The Nazca plate **flattens at ~100 km depth under central Peru** (flat-slab subduction), while in the south it dives steadily.
- Deep earthquakes (>300 km) are rare (145 in total), but **1 in 4 reaches magnitude 6+**, compared to 1 in 100 among shallow ones.
- **3 out of 4** recorded earthquakes have magnitude 4.0–4.9.
- Only **303** reached magnitude 6 or more, and **37** exceeded magnitude 7.
- About **half of the strong earthquakes (M6+) are shallow** (≤70 km), the most dangerous type.
- Yearly peaks match major earthquakes and their aftershocks: **Áncash 1970, Nazca 1996, Arequipa 2001 and Pisco 2007**.
- There is **no seasonality**: every month is within ±12% of the average.

## 🗂️ Data
- **Source:** [Catálogo Sísmico desde 1960, IGP](https://www.datosabiertos.gob.pe/dataset/cat%C3%A1logo-s%C3%ADsmico-desde-1960-instituto-geof%C3%ADsico-del-per%C3%BA-igp) — Plataforma Nacional de Datos Abiertos
- **License:** Open Data Commons Attribution License. Data © Instituto Geofísico del Perú (IGP)
- **Records:** 24,289 in the raw file → 24,281 after removing 8 duplicate rows (no missing values)
- **Fields:** date and time (UTC), latitude, longitude, depth (km), magnitude
- **Data dictionary:** [`data/IGP_diccionario_datos.xlsx`](data/IGP_diccionario_datos.xlsx)

## 🔍 Questions & findings

### 1. Where are earthquakes concentrated?
![Map](images/05_mapa.png)

Earthquakes follow the **subduction of the Nazca plate** beneath the South American plate. Shallow earthquakes (red) cluster along the coast and offshore, intermediate ones (orange) lie beneath the Andes, and deep ones (blue) concentrate in the east, near the border with Brazil. **Depth increases from west to east** as the Nazca plate sinks under the continent.

### 2. How many earthquakes were recorded per year?
![Earthquakes per year](images/01_sismos_por_anio.png)

The total number of recorded earthquakes grows over time, mainly because the seismic network expanded and now detects more small events.

![M5+ earthquakes per year](images/01b_sismos_m5_por_anio.png)

Looking only at magnitude 5+ (5,102 events), the count is more stable. The peaks match major earthquakes and their aftershock sequences: **1970** (Áncash), **1996** (Nazca), **2001** (Arequipa, the highest with 242) and **2007** (Pisco).

### 3. How are magnitudes distributed?
![Magnitudes](images/02_magnitudes.png)

**75%** of recorded earthquakes have magnitude 4.0–4.9, and only **1.25%** reached magnitude 6 or more. Earthquakes below magnitude 4 are just **4%** of the catalog, even though small quakes are far more frequent in nature. This shows the catalog does not capture all small events: it is reliable from roughly magnitude 4 upward.

### 4. Are strong earthquakes (M6+) shallow or deep?
![Depth](images/03_profundidad.png)

Of the 303 earthquakes of magnitude 6+, **52%** were shallow (≤70 km), **35%** intermediate (70–300 km) and **12%** deep (>300 km). Shallow earthquakes are the most damaging because their energy reaches the surface with less attenuation.

### 5. Are some months more active than others?
![By month](images/04_por_mes.png)

No. The average is **2,023 earthquakes per month**, and every month is within ±12% of it. Small differences are explained by aftershock sequences (e.g. Arequipa in June 2001, Pisco in August 2007) and by the number of days in each month.

## ⚠️ Data limitations
- **Detection improved over time:** early decades only recorded larger earthquakes, with less precise coordinates.
- **Small earthquakes are under-recorded:** the catalog is reliable from about magnitude 4.
- **2025 is a partial year.**
- The catalog has no records for 2024.
- Times were converted from UTC to Lima time (UTC−5) for the month and hour analysis.

## 🐍 Python version

The same analysis, reproduced in Python (pandas + matplotlib): [`notebooks/01_sismos_python.ipynb`](notebooks/01_sismos_python.ipynb). Both versions return **exactly the same results** (validation table at the end of the notebook).

Python also made it easy to go further, with **west–east depth profiles** that show how the Nazca plate sinks beneath South America:

| Central Peru (lat. −16° to −10°) | Southern Peru (lat. −18.5° to −15°) |
| --- | --- |
| ![Central profile](images/python/06_perfil_placa.png) | ![Southern profile](images/python/06b_perfil_sur.png) |
| The plate **flattens at ~100 km** for hundreds of km inland (flat-slab subduction), then dives again. Deep earthquakes reappear at 550–750 km. | The plate **dives steadily** from ~70 to ~270 km, with no flat segment and no deep earthquakes. |

**To run it:**
1. `python3 -m venv .venv && source .venv/bin/activate`
2. `pip install -r requirements.txt`
3. Open the notebook in VS Code or Jupyter.

## ⚙️ Process
1. **Raw data** downloaded from the open data portal (`data/raw/`)
2. **Cleaning in Power Query:** data types, UTC date/time conversion, Lima time (UTC−5), removed 8 duplicates rows, added year/month/hour, magnitude ranges and depth classes (`data/clean/`)
3. **Analysis** with PivotTables (`excel/`)
4. **Map** in Tableau Public
5. **Python version** reproducing the full analysis, plus depth profiles (`notebooks/`)

## 📁 Repository structure
```
├── data/
│   ├── raw/          Original IGP catalog (CSV)
│   ├── clean/        Cleaned datasets (Excel and Python versions)
│   └── IGP_diccionario_datos.xlsx
├── excel/            Power Query + PivotTable analysis
├── notebooks/        Python analysis (pandas + matplotlib)
├── images/           Excel/Tableau charts and map
│   └── python/       Python charts and depth profiles
└── requirements.txt  Python dependencies
```

## 🚀 Next steps
- Redo the analysis in **SQL** (PostgreSQL)
- Add a country outline to the Python map with **geopandas**
- Compare with the USGS catalog

---

🇪🇸 *Análisis exploratorio del catálogo sísmico oficial del IGP (1960–2025) con Excel y Tableau. 24,281 sismos analizados: los sismos se hacen más profundos de la costa hacia la selva (subducción de la placa de Nazca), 3 de cada 4 tienen magnitud entre 4.0 y 4.9, la mitad de los sismos fuertes son superficiales y los picos anuales coinciden con los grandes terremotos de Áncash, Nazca, Arequipa y Pisco.*

**Author:** Victor Documet · [LinkedIn](https://www.linkedin.com/in/victordocumet) · [GitHub](https://github.com/vicdocumet04)
