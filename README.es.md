# KNN Wine Quality Classification

Proyecto de clasificación supervisada con **K-Nearest Neighbors (KNN)** para predecir la calidad de vinos tintos a partir de variables químicas.

## Objetivo

Construir un modelo capaz de clasificar la calidad del vino en tres categorías:

- `0` → baja calidad
- `1` → calidad media
- `2` → alta calidad

El proyecto sigue una lógica de trabajo tipo bootcamp:

- carga y revisión del dataset
- limpieza mínima
- definición de la variable objetivo
- train/test split
- escalado
- entrenamiento de KNN
- evaluación
- optimización de `k`
- selección del modelo final
- guardado del pipeline
- función de predicción

## Dataset

Se utilizó el dataset de vino tinto del repositorio de 4Geeks basado en Wine Quality Data Set (UCI).

Variables predictoras:

- fixed acidity
- volatile acidity
- citric acid
- residual sugar
- chlorides
- free sulfur dioxide
- total sulfur dioxide
- density
- pH
- sulphates
- alcohol

Variable original:

- `quality`

Para este proyecto, `quality` se transformó en una variable categórica de 3 clases para reducir la fragmentación de categorías con muy pocos ejemplos.

## Preparación de datos

Durante la revisión inicial se observó que:

- el dataset no tenía valores nulos;
- todas las variables predictoras eran numéricas;
- existían duplicados exactos;
- la variable objetivo original estaba desbalanceada.

### Limpieza aplicada

Se eliminaron `240` filas duplicadas exactas.

- Filas iniciales: `1599`
- Filas finales: `1359`

### Nueva variable objetivo

Se agruparon las clases originales de esta forma:

- `quality <= 4` → `0`
- `quality in [5, 6]` → `1`
- `quality >= 7` → `2`

Distribución final:

- clase `0`: `63` observaciones
- clase `1`: `1112` observaciones
- clase `2`: `184` observaciones

Esto permitió simplificar el problema, aunque el dataset siguió estando claramente desbalanceado.

## Por qué usar KNN

KNN es un modelo razonable para este problema porque:

- trabaja bien con variables numéricas;
- no requiere asumir una relación lineal entre variables;
- permite construir una baseline clara y fácil de interpretar.

Como KNN depende de distancias entre observaciones, fue necesario **escalar las variables** antes del entrenamiento.

## Metodología

1. Carga del dataset
2. Revisión de estructura, tipos y distribución de la variable objetivo
3. Eliminación de duplicados
4. Creación de `quality_label`
5. Separación entre `X` e `y`
6. Train/test split con `stratify`
7. Escalado con `StandardScaler`
8. Entrenamiento de un modelo base con `k=5`
9. Evaluación con:
   - `accuracy_score`
   - `confusion_matrix`
   - `classification_report`
10. Búsqueda de mejores valores de `k` entre 1 y 20
11. Reentrenamiento del modelo final
12. Guardado de modelo, scaler y columnas
13. Creación de una función `predict_wine_quality()`

## Resultados

### Modelo base (`k=5`)

- Accuracy: `0.8199`

El modelo base funcionó razonablemente bien en la clase mayoritaria, pero mostró dificultades claras para detectar la clase `0` y un rendimiento moderado en la clase `2`.

### Optimización de `k`

Se probaron valores de `k` entre 1 y 20.

Resultados destacados:

- mejor `accuracy`: `k=19` → `0.8529`
- mejor `macro_f1`: `k=1` → `0.5576`

Se eligió `k=19` como modelo final porque ofrecía el mejor rendimiento global en test y se situaba en una zona más estable de la curva que los valores muy bajos de `k`.

### Modelo final (`k=19`)

- Accuracy final: `0.8529`

Interpretación:

- el modelo mejora la accuracy global respecto al baseline;
- predice muy bien la clase `1` (calidad media);
- mantiene un rendimiento intermedio en la clase `2`;
- sigue teniendo problemas importantes con la clase `0`, que no fue detectada en la evaluación final.

## Limitaciones

La principal limitación del proyecto es el **desbalance de clases**.

Aunque la accuracy final es buena, no describe por completo el comportamiento del modelo. La evaluación muestra que el rendimiento está muy concentrado en la clase mayoritaria y que las clases minoritarias siguen siendo difíciles de distinguir.

Por eso, este modelo es útil como baseline sólida, pero no como solución final si el objetivo fuera tratar todas las clases con el mismo nivel de importancia.

## Próximos pasos posibles

Si quisiera extender este proyecto, probaría:

- técnicas de reequilibrado de clases;
- validación cruzada más sistemática;
- ajuste de más hiperparámetros;
- comparación con otros modelos como árbol de decisión, random forest o boosting;
- análisis de sensibilidad con otras definiciones de la variable objetivo.

## Estructura del proyecto

```bash
.
├── data/
│   ├── raw/
│   ├── interim/
│   └── processed/
├── models/
│   ├── knn_wine_quality.pkl
│   ├── scaler.pkl
│   └── feature_columns.pkl
├── src/
│   ├── app.py
│   ├── explore.ipynb
│   └── utils.py
├── README.md
└── requirements.txt