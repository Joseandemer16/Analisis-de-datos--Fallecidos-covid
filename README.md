# 🦠 Análisis Interactivo de Fallecidos por COVID-19 en el Perú (2020–2024)

📊 **Autor:** Joseph Rojas  
🧰 **Herramientas utilizadas:** Python | Pandas | Seaborn | Excel | Power BI  
📅 **Periodo analizado:** 2020–2024  
📁 **Dataset fuente:** Ministerio de Salud del Perú (MINSA) – Registro de fallecidos COVID-19  

---

## 🎯 Objetivo del proyecto

El objetivo de este proyecto fue analizar los datos de fallecimientos por COVID-19 en el Perú para identificar las principales tendencias, patrones y factores críticos de mortalidad entre 2020 y 2024.

El análisis se desarrolló siguiendo un flujo **ETL (Extracción, Transformación y Carga)** completo:

1. **Extracción y limpieza de datos** con Python.  
2. **Cálculo de KPIs e indicadores** clave en Pandas.  
3. **Exportación y consolidación** de resultados en Excel.  
4. **Visualización dinámica e interactiva** mediante Power BI.

---

## 🧮 Procesamiento de datos (Python)

El procesamiento inicial se realizó con las librerías **Pandas**, **Matplotlib** y **Seaborn**.

### 🔹 Pasos principales:
- Carga del dataset original (`fallecidos_covid.csv`) con `pd.read_csv()`.
- Limpieza de columnas (`.str.strip()`, `.str.lower()`) y conversión de tipos (`to_datetime`, `to_numeric`).
- Cálculo de indicadores:
  - Total de fallecidos  
  - Promedio de edad  
  - Fallecidos por sexo  
  - Top 5 departamentos más afectados  
  - Fallecidos por año
- Visualización base con gráficos:
  - `countplot` (fallecidos por sexo)
  - `barplot` (departamentos más afectados)
  - `histplot` (distribución de edades)
  - `heatmap` (matriz de correlación)

---

## 📊 Exportación de resultados a Excel

Los resultados obtenidos fueron consolidados y exportados a un archivo Excel con **openpyxl**:  
`resultados_kpi_covid_completo.xlsx`

**Indicadores principales:**
| Indicador | Valor |
|------------|--------|
| Total fallecidos | 220,918 |
| Promedio de edad | 66.36 años |
| Fallecidos masculinos | 139,317 |
| Fallecidos femeninos | 81,601 |
| Top 5 departamentos | Lima, Piura, La Libertad, Callao, Arequipa |
| Fallecidos por año | 2020: 95,331 / 2021: 107,962 / 2022: 14,742 / 2023: 2,570 / 2024: 313 |

---

## 📈 Dashboard interactivo (Power BI)

Con los KPIs consolidados, se diseñó un **dashboard profesional e interactivo** en Power BI, con el título:

> “Análisis Interactivo de Fallecidos por COVID-19 en el Perú (2020–2024)”


