# PRUEBAS PSICOMÉTRICAS EN ESCALA DE AUTOESTIMA DE ROSENBERG

Psychometric exploration of the Rosenberg Self-Esteem Scale (RSE) using approximately 48.000 online observations over 'dataRSE.sav' file. Details regarding the items and variables used can be found in the 'codebook.txt' file.

The project examines its factorial structure, reliability, item functioning and descriptive differences between geographical groups.

## 1. Análisis realizados

- **Data preparation & EDA:** limpieza de datos, tratamiento de valores ausentes y exploración descriptiva y geográfica.
- **Exploratory Factor Analysis (EFA):** correlaciones policóricas, pruebas KMO y Bartlett, análisis paralelo, estimación ULS y rotación oblicua.
- **Confirmatory Factor Analysis (CFA):** contraste de un modelo de dos factores correlacionados mediante WLSMV.
- **Measurement invariance / DIF:** regresión logística ordinal para estudiar el funcionamiento diferencial de los ítems según género y país.
- **Comparative analysis:** comparación descriptiva de las puntuaciones de autoestima entre participantes de Canadá y Australia.

## 2. Principales KPIs e Insights

| Indicador | Resultado |
|---|---:|
| KMO global | 0.93 |
| Bartlett's test | χ²(45) = 178,274.7; p < .0001 |
| McDonald's Omega | 0.937 |
| Factores sugeridos (análisis paralelo) | 4 |
| RMSEA – EFA (4 factores) | 0.035 |
| RMSEA – CFA (2 factores, robusto) | 0.135 |
| DIF por género (Chi-square) | 10/10 ítems señalados |
| DIF por género (McFadden's R²) | 0/10 ítems con magnitud relevante |
| DIF Canadá–Australia | 0/10 ítems señalados |

**Comparación descriptiva de autoestima:**

- Canadá: M = 2.62; DT = 0.71 (n = 2,941).
- Australia: M = 2.57; DT = 0.67 (n = 2,378).

### Insights relevantes

- **Reliability:** el coeficiente omega (0.937) refleja una elevada consistencia interna.
- **Factorial structure:** el análisis paralelo sugiere cuatro factores, mientras que la solución de dos factores presenta un ajuste insuficiente. El AFC tampoco respalda adecuadamente el modelo de dos factores correlacionados.
- **Gender DIF:** aunque se detectan diferencias estadísticamente significativas en los ítems, su magnitud es reducida y no alcanza el umbral establecido de relevancia práctica.
- **Country DIF:** no se detecta funcionamiento diferencial entre los participantes de Canadá y Australia mediante el procedimiento aplicado.
- **Cross-country comparison:** las puntuaciones medias de autoestima son muy similares entre ambos grupos.

## 3. Archivos del proyecto

análisis.Rmd: código fuente y desarrollo del análisis.

análisis.pdf: documento científico renderizado con procedimientos, resultados y conclusiones.

## 4. Fuente de datos

Los datos del archivo 'dataRSE.sav' datos han sido extraídos originalmente de https://openpsychometrics.org/_rawdata/

*Note: The dataset comes from online participation and is not a probabilistic, nationally representative sample. Results should therefore be interpreted within the scope and limitations of the available data.*
