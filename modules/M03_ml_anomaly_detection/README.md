# M03 · ML for Anomaly Detection
### Módulo 3 — ML para Detección de Anomalías

> **Duración:** 4 semanas | **Horas:** 20–40h  
> **Libros:** HOML Ch. 3, 4, 7, 9 · AIMA Ch. 12, 19.2–19.4  
> **Certificación paralela:** [Kaggle — Intro to ML](https://www.kaggle.com/learn/intro-to-machine-learning) 🆓  
> **Proyecto al finalizar:** 🎯 P1 — Data Sentinel

---

## 🎯 Objetivo del Módulo

Al terminar este módulo podrás:
- Elegir el algoritmo correcto para detectar anomalías según el tipo de problema
- Evaluar detectores con métricas apropiadas (F1, AUC, precision/recall tradeoff)
- Construir un pipeline de detección robusto con scikit-learn
- Entender cuándo y por qué cada algoritmo falla

---

## 📖 Guía de Lectura / Reading Guide

### Semana 1
| Día | Lectura | Enfoque |
|-----|---------|---------|
| 1–2 | HOML Ch. 3: Classification (pp. 85–108) | Métricas: confusion matrix, precision, recall, F1, ROC |
| 3–4 | AIMA Ch. 12: Quantifying Uncertainty (pp. 403–425) | Probabilidad, Bayes, incertidumbre en detección |
| 5   | AIMA Ch. 19.2–19.4: Supervised Learning, Decision Trees | Teoría formal de aprendizaje supervisado |

### Semana 2
| Día | Lectura | Enfoque |
|-----|---------|---------|
| 1–2 | HOML Ch. 4: Training Models (pp. 111–151) | Gradient Descent, regularización, overfitting |
| 3–5 | HOML Ch. 7: Ensemble Learning (pp. 189–211) | Random Forest, Gradient Boosting, feature importance |

### Semana 3
| Día | Lectura | Enfoque |
|-----|---------|---------|
| 1–3 | HOML Ch. 9: Unsupervised Learning (pp. 235–275) | K-Means, DBSCAN, **Gaussian Mixtures para anomaly detection** |
| 4–5 | Ejercicios 1 y 2 del módulo | |

### Semana 4
| Día | Actividad |
|-----|-----------|
| 1–3 | Ejercicios 3 y 4 |
| 4–5 | Proyecto P1 — Data Sentinel |

---

## 🔑 Mapa de Algoritmos / Algorithm Map

```
TIPO DE PROBLEMA                   ALGORITMO RECOMENDADO
─────────────────                  ─────────────────────────────
Tengo datos etiquetados      →     RandomForest / GradientBoosting
(normal vs. anómalo)               + Métricas: F1, AUC-ROC

No tengo etiquetas           →     Isolation Forest (rápido, escalable)
(unsupervised)                     DBSCAN (densidad, sin asumir forma)
                                   One-Class SVM (kernel-based)

Quiero probabilidades        →     Gaussian Mixture Models (GMM)
de anomalía                        + Anomaly score = log-likelihood

Datos con muchas             →     PCA + reconstruction error
dimensiones                        Autoencoder (ver M05)

Series de tiempo             →     STL decomposition + residuals
                                   LSTM Autoencoder (ver M05)
```

---

## 🛠️ Ejercicios / Exercises

### Ejercicio 1 — Métricas de Evaluación para Detección de Errores
**Tipo:** Código + Análisis | **Tiempo:** 60–90 min  
**Archivo:** `exercises/E01_metrics.ipynb`

**Contexto crítico:**  
En seguridad de datos, los errores de tipo I y II tienen costos muy distintos:
- **Falso Positivo (FP):** Alerta de error que no existe → coste operacional, equipo interrumpido
- **Falso Negativo (FN):** Error real no detectado → pérdida de datos, brecha de seguridad

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.metrics import (
    confusion_matrix, classification_report,
    precision_recall_curve, roc_curve, auc
)
import seaborn as sns

# Simula predicciones de un detector de anomalías
np.random.seed(42)
n = 500

# Ground truth: 10% de los datos son anómalos (clase desbalanceada — realista)
y_true = np.random.choice([0, 1], size=n, p=[0.90, 0.10])

# Detector imperfecto: probabilidades de ser anómalo
y_scores = np.where(
    y_true == 1,
    np.random.beta(5, 2, n),   # Anómalos: scores altos (pero no perfectos)
    np.random.beta(2, 5, n)    # Normales: scores bajos (pero con algo de ruido)
)

# TAREA 1: Prueba diferentes thresholds y observa el tradeoff
thresholds = [0.3, 0.5, 0.7, 0.9]

for t in thresholds:
    y_pred = (y_scores >= t).astype(int)
    cm = confusion_matrix(y_true, y_pred)
    # TODO: calcula y muestra: TP, FP, FN, TN, Precision, Recall, F1
    # Hint: usa classification_report o calcula manualmente

# TAREA 2: Curva Precision-Recall
# precision_recall_curve retorna arrays de precision, recall para todos los thresholds
# Plotea la curva y marca dónde está F1 máximo
# ¿Por qué la curva PR es más informativa que ROC cuando hay desbalance de clases?

# TAREA 3: Curva ROC y AUC
# Plotea ROC curve con fpr vs tpr
# Calcula el AUC

# TAREA 4 (análisis escrito en celda Markdown):
# Para nuestro sistema de seguridad de datos:
# (a) ¿Qué threshold elegirías? Justifica con el contexto de negocio.
# (b) ¿Cuándo preferirías optimizar Recall sobre Precision?
# (c) Explica en tus palabras qué mide el AUC.
```

---

### Ejercicio 2 — Isolation Forest vs. Gaussian Mixture Models
**Tipo:** Código + Comparación | **Tiempo:** 90–120 min  
**Archivo:** `exercises/E02_anomaly_algorithms.ipynb`

```python
import numpy as np
import pandas as pd
from sklearn.ensemble import IsolationForest
from sklearn.mixture import GaussianMixture
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import f1_score, roc_auc_score
import matplotlib.pyplot as plt

# Dataset: simula logs de acceso a una base de datos
np.random.seed(42)
n_normal = 900
n_anomaly = 100

# Comportamiento normal: accesos durante horario laboral, pequeños volúmenes
normal_data = np.column_stack([
    np.random.normal(loc=10, scale=2, size=n_normal),  # hora del día (9am-5pm ~10)
    np.random.normal(loc=50, scale=10, size=n_normal), # registros consultados
    np.random.normal(loc=0.1, scale=0.05, size=n_normal) # tasa de error
])

# Anomalías: accesos nocturnos con volúmenes inusuales (posible exfiltración)
anomaly_data = np.column_stack([
    np.random.normal(loc=2, scale=1, size=n_anomaly),   # hora: madrugada
    np.random.normal(loc=500, scale=100, size=n_anomaly), # volumen alto
    np.random.normal(loc=0.5, scale=0.2, size=n_anomaly)  # alta tasa de error
])

X = np.vstack([normal_data, anomaly_data])
y_true = np.array([0]*n_normal + [1]*n_anomaly)  # 0=normal, 1=anomalía

# Normaliza los datos
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

# ─────────────────────────────────────────────
# TAREA 1: Isolation Forest
# ─────────────────────────────────────────────
# Documenta: ¿Cómo funciona Isolation Forest? (en un comentario de 5 líneas)
# contamination=0.1 porque sabemos que ~10% son anomalías
iso_forest = IsolationForest(contamination=0.1, random_state=42)
# TODO: fit, predict, calcular F1 y AUC
# Nota: IsolationForest retorna -1 para anomalías y 1 para normales
# Necesitas convertir: -1 → 1, 1 → 0

# ─────────────────────────────────────────────
# TAREA 2: Gaussian Mixture Models
# ─────────────────────────────────────────────
# Documenta: ¿Cómo detecta anomalías GMM? (en un comentario de 5 líneas)
gmm = GaussianMixture(n_components=2, random_state=42)
# TODO: fit en datos normales SOLAMENTE (X_scaled[:n_normal])
# Luego: score_samples() retorna log-likelihood de cada punto
# Anomalías = puntos con log-likelihood muy bajo (por debajo de un threshold)
# Tip: usa el percentil 10 como threshold

# ─────────────────────────────────────────────
# TAREA 3: Visualización comparativa
# ─────────────────────────────────────────────
# Crea un subplot 2x2:
# [0,0] Scatter hora vs volumen, coloreado por y_true
# [0,1] Scatter hora vs volumen, coloreado por predicción IF
# [1,0] Scatter hora vs volumen, coloreado por predicción GMM
# [1,1] Tabla comparativa: F1, AUC, FP rate, FN rate para cada modelo

# ─────────────────────────────────────────────
# TAREA 4: Análisis (celda Markdown)
# ─────────────────────────────────────────────
# Responde:
# 1. ¿En qué tipo de anomalías gana Isolation Forest?
# 2. ¿En qué tipo gana GMM?
# 3. Para detectar exfiltración de datos (el escenario del ejercicio),
#    ¿cuál recomendarías? ¿Por qué?
# 4. ¿Qué pasa si el `contamination` de IF está mal calibrado?
```

---

### Ejercicio 3 — Pipeline Scikit-learn para Detección Automática
**Tipo:** Código | **Tiempo:** 60–90 min  
**Archivo:** `exercises/E03_pipeline.ipynb`

**Objetivo:** Construir un `Pipeline` reutilizable que encapsule preprocesamiento + detección.

```python
from sklearn.pipeline import Pipeline
from sklearn.compose import ColumnTransformer
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.ensemble import IsolationForest, RandomForestClassifier
from sklearn.impute import SimpleImputer
import pandas as pd
import numpy as np

# Dataset con features mixtas (numéricas + categóricas) y valores faltantes
# Simula un dataset de eventos de sistema con ruido realista
np.random.seed(42)
n = 500

df = pd.DataFrame({
    # Features numéricas
    'response_time_ms': np.random.exponential(100, n),
    'error_count': np.random.poisson(1, n),
    'bytes_transferred': np.random.lognormal(8, 2, n),
    # Feature con valores faltantes (15% de NaN — dato real)
    'cpu_usage': np.where(np.random.rand(n) > 0.15,
                          np.random.uniform(0, 100, n), np.nan),
    # Feature categórica
    'event_type': np.random.choice(['read', 'write', 'delete', 'admin'], n),
})

# Inyecta anomalías (10%)
anomaly_idx = np.random.choice(n, 50, replace=False)
df.loc[anomaly_idx, 'error_count'] += 20
df.loc[anomaly_idx, 'response_time_ms'] *= 10
y = np.zeros(n)
y[anomaly_idx] = 1

# ─────────────────────────────────────────────
# TAREA 1: Define los transformers
# ─────────────────────────────────────────────
numerical_features = ['response_time_ms', 'error_count',
                      'bytes_transferred', 'cpu_usage']
categorical_features = ['event_type']

# Para numéricas: imputa con mediana, luego escala
numerical_transformer = Pipeline(steps=[
    ('imputer', SimpleImputer(strategy='median')),
    ('scaler', StandardScaler())
])

# Para categóricas: OneHotEncoder
categorical_transformer = Pipeline(steps=[
    ('onehot', OneHotEncoder(handle_unknown='ignore'))
])

# TODO: Combina con ColumnTransformer
preprocessor = ColumnTransformer(
    transformers=[
        # ('num', numerical_transformer, numerical_features),
        # ('cat', categorical_transformer, categorical_features),
    ]
)

# ─────────────────────────────────────────────
# TAREA 2: Pipeline completo con Isolation Forest
# ─────────────────────────────────────────────
# TODO: Crea un Pipeline que combine preprocessor + IsolationForest
# Nombre el pipeline: anomaly_pipeline

# ─────────────────────────────────────────────
# TAREA 3: Entrena, predice y evalúa
# ─────────────────────────────────────────────
# TODO: fit el pipeline, obtén predicciones, calcula F1

# ─────────────────────────────────────────────
# TAREA 4: Serializa el pipeline
# ─────────────────────────────────────────────
import joblib
# TODO: guarda el pipeline con joblib.dump
# Cárgalo de nuevo y verifica que las predicciones son idénticas
# Esto simula despliegue en producción

# PREGUNTA REFLEXIÓN (en Markdown):
# ¿Por qué es crítico que el pipeline incluya el preprocesamiento
# y no solo el modelo? ¿Qué problemas evita esto en producción?
```

---

### Ejercicio 4 — Análisis Comparativo: ¿Qué Detecta Cada Algoritmo?
**Tipo:** Análisis + Código | **Tiempo:** 60 min  
**Archivo:** `exercises/E04_comparison_analysis.md`

Crea un dataset con **4 tipos distintos de "problemas de datos"** y prueba cada algoritmo:

| Tipo de Problema | Descripción | Algoritmo que funciona mejor |
|-----------------|-------------|------------------------------|
| **Valores outlier** | Un campo tiene valor 999x la media | ? |
| **Patrón de acceso inusual** | Muchos registros leídos a las 3am | ? |
| **Corrupción silenciosa** | Datos que parecen válidos pero son incorrectos | ? |
| **Drift gradual** | Los valores van cambiando lentamente | ? |

Para cada tipo:
1. Genera datos sintéticos que representen el problema
2. Aplica Isolation Forest, GMM y Random Forest (si tienes etiquetas)
3. Reporta qué tan bien lo detecta cada uno (F1 o tasa de detección)
4. Concluye con una guía de cuándo usar cada uno

---

## 🎯 Proyecto P1 — Data Sentinel

**Archivo:** `projects/P1_data_sentinel/`

### Descripción

Construye la clase `DataSentinel` — el primer componente real de tu sistema GUARDIAN.

```python
class DataSentinel:
    """
    Agente de monitoreo de calidad de datos.
    
    Combina múltiples detectores de anomalías y produce
    un reporte estructurado con nivel de confianza.
    
    Parámetros:
        contamination (float): proporción esperada de anomalías (default: 0.05)
        detectors (list): lista de detectores a usar
    """
    
    def __init__(self, contamination=0.05):
        # TODO: inicializa los 3 detectores
        # 1. IsolationForest
        # 2. GaussianMixture  
        # 3. OneClassSVM (o LocalOutlierFactor)
        pass
    
    def fit(self, X: pd.DataFrame) -> 'DataSentinel':
        """Entrena todos los detectores sobre datos normales."""
        pass
    
    def analyze(self, X: pd.DataFrame) -> dict:
        """
        Analiza un batch de datos y retorna reporte estructurado.
        
        Returns:
            {
                'anomaly_indices': [lista de índices anómalos],
                'anomaly_scores': {índice: score_promedio},
                'detector_votes': {
                    'IsolationForest': [0/1 por fila],
                    'GMM': [0/1 por fila],
                    'OneClassSVM': [0/1 por fila]
                },
                'confidence': float,  # acuerdo entre detectores (0-1)
                'summary': {
                    'total_records': int,
                    'anomalies_detected': int,
                    'anomaly_rate': float,
                    'high_confidence_anomalies': int  # votación unánime
                }
            }
        """
        pass
    
    def generate_report(self, X: pd.DataFrame) -> str:
        """Genera un reporte legible en texto."""
        pass
```

### Requisitos del proyecto:
- [ ] Los 3 detectores corren y sus resultados se combinan por votación
- [ ] El `confidence` refleja el acuerdo entre detectores (0 = todos en desacuerdo, 1 = todos de acuerdo)
- [ ] `generate_report()` produce un string legible con los hallazgos principales
- [ ] El código tiene docstrings y comentarios explicando decisiones de diseño
- [ ] Incluye un notebook `demo.ipynb` que muestre el DataSentinel en acción
- [ ] El DataSentinel puede guardarse y cargarse con `joblib` (para usar en M04)

### Criterios de evaluación (usar prompt de proyectos):
| Criterio | Peso |
|----------|------|
| Los 3 detectores funcionan correctamente | 30% |
| La lógica de votación y confianza es correcta | 25% |
| El reporte es informativo y legible | 20% |
| Calidad del código (docstrings, estructura) | 15% |
| Notebook demo con visualizaciones | 10% |

---

## ✅ Checklist de Completitud

- [ ] Leí HOML Ch. 3 (classification metrics)
- [ ] Leí HOML Ch. 9 (anomaly detection sections)
- [ ] Completé E01 (métricas) — entiendo precision/recall tradeoff
- [ ] Completé E02 (IF vs GMM) — puedo explicar cuándo usar cada uno
- [ ] Completé E03 (pipeline) — tengo un pipeline serializable
- [ ] Completé E04 (análisis comparativo)
- [ ] Completé el Proyecto P1 — DataSentinel funciona con 3 detectores
- [ ] Usé el prompt de evaluación de proyectos para revisión

> **Siguiente módulo → M04 Multi-Agent Systems**  
> Ahora que tienes un detector de anomalías funcional, aprenderás a convertirlo en un agente dentro de un sistema multi-agente coordinado.
