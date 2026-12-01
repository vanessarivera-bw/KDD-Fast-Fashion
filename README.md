<div align="center">

# 👕 Análisis KDD: Precio e Impacto Ambiental en el *Fast Fashion*

**Aplicación del proceso *Knowledge Discovery in Databases* (KDD) para evaluar si el precio promedio de las prendas explica las emisiones de carbono, el consumo de agua y los residuos textiles en grandes marcas de moda rápida.**

![Estado](https://img.shields.io/badge/Estado-Completado-2ea44f?style=for-the-badge)
![Metodología](https://img.shields.io/badge/Metodología-Proceso%20KDD-0969da?style=for-the-badge)
![Dataset](https://img.shields.io/badge/Dataset-Kaggle%20%7C%203%2C000%20Registros-20beff?style=for-the-badge)
![Lenguaje](https://img.shields.io/badge/Análisis-R-276DC3?style=for-the-badge&logo=r&logoColor=white)
![Institución](https://img.shields.io/badge/UV-Ciencia%20de%20Datos-1f6feb?style=for-the-badge)

</div>

---

## 📌 Descripción del Proyecto

El modelo de negocio del *fast fashion* se sustenta en ciclos acelerados de producción y precios accesibles, generando una fuerte huella ecológica. Este proyecto aplica las cinco etapas del proceso **KDD (*Knowledge Discovery in Databases*)** sobre un conjunto de datos de **Kaggle** (`3,000 filas × 25 columnas`) para investigar cuantitativamente si el precio promedio de una prenda se asocia con su impacto ambiental y cómo varía este comportamiento entre cinco marcas globales: **Forever 21, H&M, Shein, Uniqlo y Zara**.

### ❓ Pregunta de Investigación

> **¿Existe una relación entre el precio de las prendas y su impacto ambiental, y cómo varía esta relación entre las diferentes marcas de *fast fashion*?**

### 🎯 Objetivo

Analizar la relación entre el precio promedio de las prendas (`Avg_Item_Price_USD`) y tres indicadores ambientales clave: **emisiones de carbono**, **consumo de agua** y **residuos enviados a vertederos**.

---

## 🔄 Flujo Metodológico (Proceso KDD)

```mermaid
flowchart LR
    A["1. Selección de Datos<br/>Kaggle: 3,000 × 25<br/>7 variables clave"] --> B["2. Limpieza y Preprocesamiento<br/>0 nulos · 0 duplicados<br/>-2 registros negativos en agua"]
    B --> C["3. Transformación<br/>Variable Nivel_Precio<br/>Percentiles 33 y 66"]
    C --> D["4. Minería de Datos<br/>Correlaciones de Pearson<br/>Comparación por nivel y marca"]
    D --> E["5. Evaluación e Interpretación<br/>Relación lineal nula (~0)<br/>Insights y límites del precio"]
```

---

## 🗂️ Selección, Limpieza y Transformación de Datos

### Variables Seleccionadas

| Variable | Descripción |
| :--- | :--- |
| `Brand` | Marca de *fast fashion* analizada. |
| `Avg_Item_Price_USD` | Precio promedio de las prendas (USD). |
| `Carbon_Emissions_tCO2e` | Emisiones de carbono ($t\text{CO}_2\text{e}$). |
| `Water_Usage_Million_Litres` | Consumo de agua (millones de litros). |
| `Landfill_Waste_Tonnes` | Residuos enviados a vertederos (toneladas). |
| `Monthly_Production_Tonnes` | Volumen de producción mensual (toneladas). |
| `Release_Cycles_Per_Year` | Ciclos de lanzamiento de colecciones por año. |

### Limpieza y Preprocesamiento
* **Integridad:** Se confirmó la ausencia de valores faltantes (`NA`) y registros duplicados.
* **Reducción de dimensionalidad:** Se descartaron las columnas no vinculadas al objetivo para simplificar el análisis.
* **Detección de anomalías:** El resumen estadístico reveló valores físicamente imposibles (negativos) en el consumo de agua, con un mínimo de **`-38.06` millones de litros**; se eliminaron **2 registros inconsistentes** para preservar la validez del análisis.

### Ingeniería de Características (`Nivel_Precio`)
Para contrastar el impacto por segmentos sin imponer rangos arbitrarios, se discretizó `Avg_Item_Price_USD` utilizando los **percentiles 33 y 66**:

| Nivel de Precio | Criterio (USD) |
| :--- | :--- |
| **Bajo** | $\le \$17.79$ |
| **Medio** | $\$17.79 - \$21.96$ |
| **Alto** | $> \$21.96$ |

---

## 📊 Resultados de Minería de Datos

### 1. Correlación entre Precio e Indicadores Ambientales

| Relación analizada | Coeficiente de correlación ($r$) | Interpretación |
| :--- | :---: | :--- |
| Precio — Emisiones de carbono | **-0.0109** | Relación lineal prácticamente nula |
| Precio — Consumo de agua | **0.0334** | Relación lineal prácticamente nula |
| Precio — Residuos en vertederos | **-0.0154** | Relación lineal prácticamente nula |

### 2. Promedios Ambientales por Nivel de Precio

| Nivel de Precio | Emisiones de carbono ($t\text{CO}_2\text{e}$) | Consumo de agua (M litros) | Residuos (toneladas) |
| :--- | :---: | :---: | :---: |
| **Bajo** | 10,023.91 | 196.65 | 793.47 |
| **Medio** | 9,986.50 | 204.60 | 795.44 |
| **Alto** | 10,001.31 | 201.50 | 796.14 |

### 3. Comparación entre Marcas

| Marca | Precio promedio (USD) | Emisiones de carbono ($t\text{CO}_2\text{e}$) | Consumo de agua (M litros) | Residuos (toneladas) |
| :--- | :---: | :---: | :---: | :---: |
| **Forever 21** | $19.85 | 9,926.94 | 204.51 | **806.19** |
| **H&M** | $19.80 | 10,084.84 | 197.99 | 791.43 |
| **Shein** | **$20.10** | 9,950.31 | 196.04 | 792.91 |
| **Uniqlo** | $19.96 | **10,097.61** | **204.57** | 789.36 |
| **Zara** | $19.99 | 9,945.68 | 202.06 | 794.57 |

---


---

## 💡 Hallazgos e Interpretación

* **El precio no predice el impacto ambiental:** Todas las correlaciones se ubican muy cercanas a cero y las nubes de dispersión no muestran tendencia lineal; pagar un precio ligeramente mayor o menor dentro de estas marcas no implica sistemáticamente una menor huella ambiental.
* **Homogeneidad entre segmentos:** Los niveles *Bajo*, *Medio* y *Alto* presentan promedios prácticamente equivalentes en emisiones (~10,000 $t\text{CO}_2\text{e}$), agua (~200 M litros) y residuos (~795 toneladas).
* **Sin una marca consistentemente "más limpia":** **Uniqlo** registra los promedios más altos en emisiones de carbono y consumo de agua, mientras que **Forever 21** encabeza la generación de residuos. Sin embargo, las brechas entre las cinco marcas son reducidas y ninguna logra minimizar los tres indicadores de forma simultánea.
* **Trabajo futuro:** Para modelar con mayor precisión el impacto ambiental del *fast fashion*, resulta necesario incorporar variables operativas y estructurales como el volumen de producción mensual, la composición de materiales y la frecuencia de ciclos de lanzamiento.

---


## 📚 Referencias

* **GeeksforGeeks. (2025).** *KDD process in databases*. [https://www.geeksforgeeks.org/dbms/kdd-process-in-data-mining/](https://www.geeksforgeeks.org/dbms/kdd-process-in-data-mining/)
* **Trajkovski, G. (s. f.).** *Introducción a la ciencia de datos*. Excelsior University. [https://express.excelsior.edu/datascience/](https://express.excelsior.edu/datascience/)

---

## 👥 Autoras y Créditos Académicos

* **Vanessa Guadalupe Méndez Lara** — *Autora*
* **Vanessa Lizeth Rivera Baez** — *Autora*
* **Asesoría académica:** Lorena López Lozada
* **Institución:** Universidad Veracruzana — Facultad de Estadística e Informática (Región Xalapa)
* **Programa:** Licenciatura en Ingeniería en Ciencia de Datos · *Metodología de la Investigación* (Septiembre de 2026)
