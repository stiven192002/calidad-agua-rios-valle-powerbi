# Calidad del Agua en los Ríos del Valle del Cauca

**Dashboard analítico en Power BI** que identifica qué ríos presentan peor calidad del agua, en qué tramos se deteriora y qué factores del territorio explican las diferencias.

---

## Vista del dashboard

![Resumen](Imagenes/01_resumen.png)

![Tendencias](Imagenes/02_tendencias.png)

![Clima vs. calidad](Imagenes/03_clima_calidad.png)

---

---

## Contexto y objetivo

La calidad del agua de los ríos del Valle del Cauca es un tema de interés ambiental y de salud pública. Este proyecto parte de una pregunta concreta:

> **¿Qué ríos están en peor estado, en qué parte de su recorrido se degrada el agua y qué explica esas diferencias?**

Para responderla se analizaron **2.335 muestreos** en **8 ríos** entre **enero y junio de 2024**, combinando el Índice de Calidad del Agua (ICA), el pH, el uso del suelo de cada cuenca y datos hidroclimáticos por municipio.

## Hallazgos principales

| # | Hallazgo |
|---|---|
| 1 | La calidad general del departamento es **"Regular"**, con un ICA promedio de **62,35**. |
| 2 | **Río Cauca** (ICA 43,7) y **Cañaveralejo** (ICA 47,7) están en estado **"Malo"**: el 76 % y el 60 % de sus muestreos, respectivamente, caen en esa categoría. |
| 3 | **Pance** (ICA 83,3) es el único río en estado **"Bueno"**; Dagua (75,1) se acerca. |
| 4 | **El agua se degrada a lo largo del recorrido:** en los 8 ríos el ICA baja de la *Entrada* a la *Salida* (ej. Río Cauca: 52,8 → 34,1; Pance: 92,0 → 73,6). |
| 5 | **El uso del suelo explica las diferencias:** las cuencas protegidas o forestales (Pance, Dagua) son las más limpias; las que reciben vertimientos urbanos y agroindustriales (Cañaveralejo, Río Cauca) son las más afectadas. |
| 6 | **No hay una tendencia temporal clara** en el periodo: el ICA mensual se mantiene estable (~62) entre enero y junio de 2024. |

## Contenido del dashboard

| Página | Qué muestra |
|---|---|
| **Resumen** | KPIs (ICA promedio, pH promedio, % de muestreos en estado malo, total de muestreos), distribución por clasificación y comparación entre ríos. |
| **Tendencias** | Evolución mensual del ICA y del pH. |
| **Clima vs. calidad** | Contexto hidroclimático (precipitación y temperatura) por municipio. |

**Filtros interactivos:** río, cuenca, punto de muestreo (Entrada / Punto Medio / Salida) y fecha.

**Ríos analizados:** Aguacatal, Cali, Cañaveralejo, Dagua, Lili, Meléndez, Pance y Río Cauca.

## Metodología

- **ICA:** el valor proviene directamente de la API de la fuente; no fue recalculado.
- **Clasificación del ICA** (según los datos de origen):

| Clasificación | Rango ICA |
|---|---|
| 🔴 Malo | < 51 |
| 🟡 Regular | 51 – 79,9 |
| 🟢 Bueno | ≥ 80 |

- **% Malo:** muestreos clasificados como "Malo" sobre el total de muestreos.
- **Uso del suelo:** se asoció a cada cuenca su uso principal para interpretar las diferencias de calidad.

## Modelo de datos

Archivo: [`data/calidad_agua_valle_final.xlsx`](data/calidad_agua_valle_final.xlsx)

| Tabla | Descripción |
|---|---|
| `Datos Muestreo` | Fecha, río, punto (Entrada / Punto Medio / Salida), estación, municipio, pH, ICA y clasificación. |
| `Promedios por Río` | Agregados por río (muestras, pH, ICA, clasificación). |
| `Promedio Departamento` | Indicadores globales del Valle del Cauca. |
| `Uso Suelo y Territorio` | Uso principal del suelo por cuenca e interpretación del resultado. |
| `Registros Hidroclimáticos` | Precipitación (mm) y temperatura promedio (°C) por municipio. |

## Limitaciones

- **Periodo corto:** enero – junio de 2024. No permite concluir sobre tendencias de largo plazo.
- **Datos hidroclimáticos estáticos:** hay un valor por municipio (no una serie temporal), por lo que sirven como contexto pero **no permiten establecer causalidad** entre lluvia y ICA.
- **Interpretación descriptiva:** la relación con el uso del suelo es cualitativa, no un modelo estadístico.

## Próximos pasos

- Ampliar el periodo de análisis para evaluar tendencias en el tiempo.
- Incorporar series hidroclimáticas mensuales para probar relaciones con el ICA.
- Analizar los parámetros individuales que componen el ICA.

## Herramientas

- Power BI Desktop
- DAX
- Excel

## Estructura del repositorio

- `Dashboard_calidad_agua.pbix`
- `README.md`
- `data/calidad_agua_valle_final.xlsx`

## Cómo abrirlo

1. Descarga `Dashboard_calidad_agua.pbix`.
2. Ábrelo con [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (gratuito, solo Windows).
3. Si solicita actualizar datos, apunta a la carpeta `data/`.

## Fuente de los datos

Datos abiertos de la **CVC – Corporación Autónoma Regional del Valle del Cauca**, obtenidos vía API:

- *Calidad de Ríos*
- *Estaciones Hidrológicas*

Periodo: enero – junio de 2024.

## Autor

**Yeison Stiven Chaparro Campos**
[LinkedIn](https://www.linkedin.com/in/yeison-stiven-chaparro-campos-8b0075278/)
