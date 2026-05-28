# M01 · Foundations of AI & ML
### Módulo 1 — Fundamentos

> **Duración:** 2 semanas | **Horas:** 10–20h  
> **Libros:** AIMA Ch. 1–2 · HOML Ch. 1–2  
> **Certificación paralela:** [Google ML Crash Course](https://developers.google.com/machine-learning/crash-course) 🆓

---

## 🎯 Objetivo del Módulo / Module Goal

Al terminar este módulo podrás:
- Definir con precisión qué es un agente inteligente y su entorno usando el framework PEAS
- Distinguir los tipos de Machine Learning y cuándo aplica cada uno
- Ejecutar un pipeline ML completo de principio a fin
- Articular por qué un agente ML es la herramienta adecuada para detectar pérdida de datos

---

## 📖 Guía de Lectura / Reading Guide

### Semana 1
| Día | Lectura | Tiempo est. |
|-----|---------|-------------|
| 1–2 | AIMA Ch. 1: What is AI? (pp. 19–52) | 2–3h |
| 3–4 | AIMA Ch. 2: Intelligent Agents (pp. 54–78) | 2–3h |
| 5   | HOML Ch. 1: The ML Landscape (pp. 1–33) | 1–2h |

### Semana 2
| Día | Lectura | Tiempo est. |
|-----|---------|-------------|
| 1–3 | HOML Ch. 2: End-to-End ML Project (pp. 35–83) | 3–4h |
| 4–5 | Ejercicios del módulo (ver abajo) | 3–4h |

> 💡 **Tip de lectura:** No intentes memorizar todo. Lee buscando responder: *"¿Cómo aplica esto a un sistema que detecta errores en datos?"*

---

## 🔑 Conceptos Clave / Key Concepts

### Glosario formal — aprende estas definiciones exactas

| Término | Definición formal | Ejemplo en seguridad de datos |
|---------|-------------------|-------------------------------|
| **Agent** | An entity that perceives its environment through sensors and acts upon it through actuators | Monitor que lee logs y ejecuta alertas |
| **PEAS** | Performance measure, Environment, Actuators, Sensors | Ver ejercicio 1 |
| **Rational Agent** | An agent that acts to maximize its expected performance measure | Agente que minimiza falsos positivos en detección |
| **Fully / Partially Observable** | Whether the agent has complete access to environment state | Pipeline de datos: parcialmente observable |
| **Supervised Learning** | Learning from labeled examples (input → known output) | Clasificar logs como "normal" vs "anómalo" |
| **Unsupervised Learning** | Finding structure in unlabeled data | Agrupar patrones de error sin etiquetas previas |
| **Overfitting** | Model performs well on training data but poorly on new data | Detector entrenado solo en ataques conocidos |
| **Cross-validation** | Technique to estimate model performance on unseen data | Validar detector con datos de producción |

---

## 🛠️ Ejercicios / Exercises

### Ejercicio 1 — PEAS Framework para un Agente de Seguridad de Datos
**Tipo:** Teórico-analítico | **Tiempo:** 45 min

**Contexto:**  
Imagina un agente inteligente cuyo trabajo es monitorear un pipeline ETL (Extract, Transform, Load) de una empresa y detectar cuando hay pérdida o corrupción de datos.

**Tarea:**  
Completa la siguiente tabla PEAS para este agente:

```
┌──────────────────────────┬────────────────────────────────────────────┐
│ PEAS Component           │ Tu definición para este agente             │
├──────────────────────────┼────────────────────────────────────────────┤
│ Performance Measure      │ [¿Qué mide el éxito? ¿Cómo sabe si        │
│                          │  hizo bien su trabajo?]                    │
├──────────────────────────┼────────────────────────────────────────────┤
│ Environment              │ [¿Con qué interactúa? ¿Es estático o       │
│                          │  dinámico? ¿Observable o parcial?]         │
├──────────────────────────┼────────────────────────────────────────────┤
│ Actuators                │ [¿Qué acciones puede tomar?]               │
├──────────────────────────┼────────────────────────────────────────────┤
│ Sensors                  │ [¿Qué información percibe?]                │
└──────────────────────────┴────────────────────────────────────────────┘
```

**Preguntas adicionales (responde en 2-3 líneas cada una):**
1. ¿Es este entorno *episodic* o *sequential*? ¿Por qué importa para el diseño del agente?
2. ¿Qué haría diferente un *reflex agent* vs. un *goal-based agent* ante un error detectado?
3. ¿Qué tipo de ML (supervisado / no supervisado / RL) usarías para entrenar el agente? Justifica.

---

### Ejercicio 2 — Pipeline ML Completo con Datos de Errores
**Tipo:** Código | **Tiempo:** 90–120 min

**Objetivo:** Ejecutar un pipeline ML completo sobre datos reales, documentando cada decisión.

**Setup — crea el archivo** `exercises/E01_pipeline.ipynb`:

```python
# PASO 0: Instalación y imports
# pip install scikit-learn pandas numpy matplotlib seaborn

import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.preprocessing import StandardScaler
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report, confusion_matrix
import matplotlib.pyplot as plt
import seaborn as sns

# PASO 1: Genera un dataset sintético de "eventos en un pipeline de datos"
np.random.seed(42)
n_samples = 1000

# Features que un pipeline podría tener
data = {
    'missing_values_pct': np.random.beta(2, 8, n_samples) * 100,  # % de nulos
    'type_mismatch_count': np.random.poisson(2, n_samples),        # errores de tipo
    'duplicate_rows_pct': np.random.beta(1, 15, n_samples) * 100,  # duplicados
    'processing_time_ms': np.random.lognormal(5, 1, n_samples),    # latencia
    'records_processed': np.random.randint(100, 10000, n_samples),
}

df = pd.DataFrame(data)

# Etiqueta: 1 = pipeline con problema, 0 = normal
# Regla: problema si hay muchos nulos O muchos type mismatches O alta latencia
df['has_error'] = (
    (df['missing_values_pct'] > 15) |
    (df['type_mismatch_count'] > 5) |
    (df['processing_time_ms'] > 500)
).astype(int)

print(f"Dataset shape: {df.shape}")
print(f"Error rate: {df['has_error'].mean():.2%}")
print(df.head())
```

**Tareas a completar en el notebook:**

1. **Exploración (EDA):**
   - Visualiza la distribución de cada feature
   - Crea un heatmap de correlaciones
   - Analiza el balance de clases (¿hay desbalance?)

2. **Preparación de datos:**
   - Separa features (X) y target (y)
   - Aplica `train_test_split` con 80/20 y `random_state=42`
   - Aplica `StandardScaler` (**solo fit en train, transform en ambos**)
   - Escribe un comentario explicando POR QUÉ no puedes hacer fit en test

3. **Modelo:**
   - Entrena un `RandomForestClassifier`
   - Evalúa con `cross_val_score` (5 folds)
   - Imprime el `classification_report` en el test set

4. **Análisis:**
   - Visualiza la confusion matrix con seaborn
   - Muestra feature importances
   - Responde en una celda markdown: *"Si este fuera un sistema real de seguridad, ¿preferiría minimizar falsos positivos o falsos negativos? ¿Por qué?"*

---

### Ejercicio 3 — Reflexión Formal: Agente Reactivo vs. Deliberativo
**Tipo:** Análisis escrito | **Tiempo:** 30 min

**Crea el archivo** `exercises/E03_reflection.md`:

Escribe (máximo 400 palabras) comparando dos enfoques para un agente de gestión de errores:

**Agente A — Simple Reflex:**  
*"Si detecta más del 10% de nulos → envía alerta"*

**Agente B — Goal-Based:**  
*"Mantiene modelo del pipeline, razona sobre causas del error y elige la acción de recuperación más adecuada"*

Tu análisis debe incluir:
- En qué escenarios el Agente A es suficiente y más eficiente
- En qué escenarios el Agente A fallaría y necesitaríamos el B
- Un ejemplo concreto de decisión que el B toma mejor que el A
- Referencia a AIMA Ch. 2.4 (The Structure of Agents)

---

## 🧪 Test del Módulo M01

**Instrucciones:**
1. Lee las preguntas ANTES de revisar las respuestas
2. Intenta responder sin mirar el libro
3. Luego compara con los capítulos correspondientes
4. Usa el prompt en `resources/prompts/eval_prompt_template.md` para que una IA evalúe tus respuestas

---

### Sección A — Conceptos (30 pts)

**A1.** Un agente de monitoreo de datos puede observar solo el 60% del pipeline en tiempo real debido a limitaciones de red. Según AIMA, este entorno es:

- a) Fully observable y estático
- b) Partially observable y dinámico ✅
- c) Fully observable y estocástico
- d) Unobservable y episódico

*Capítulo de referencia: AIMA 2.3*

**A2.** En el contexto de detectar errores en datos, el "overfitting" significa que:

- a) El modelo es demasiado simple para capturar patrones de error
- b) El modelo detecta perfectamente los errores de entrenamiento pero falla con nuevos tipos de errores ✅
- c) El modelo requiere demasiados datos para entrenarse
- d) El modelo es muy lento para aplicaciones en tiempo real

*Capítulo de referencia: HOML 1 (Overfitting the Training Data)*

**A3.** ¿Cuál de estos problemas de seguridad de datos es mejor abordado con **aprendizaje no supervisado**?

- a) Clasificar si un log es ataque o acceso legítimo (tengo 10,000 ejemplos etiquetados)
- b) Predecir cuántos registros faltarán mañana dado el histórico
- c) Detectar patrones de acceso inusuales en un sistema sin historial de ataques conocidos ✅
- d) Decidir qué acción de recuperación ejecutar en respuesta a un error

*Capítulo de referencia: HOML 1 (Types of ML Systems)*

---

### Sección B — Análisis de Código (30 pts)

El siguiente código tiene un error sutil pero crítico en un pipeline de producción:

```python
from sklearn.preprocessing import StandardScaler
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)

# Normalización
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)        # ← Línea problemática

X_train_scaled = X_scaled[:len(X_train)]
X_test_scaled = X_scaled[len(X_train):]
```

**Preguntas:**
1. ¿Cuál es el error? (sé específico con el nombre del problema)
2. ¿Por qué este error sería especialmente problemático en un sistema de detección de amenazas?
3. Reescribe las líneas 5-8 correctamente.

*Respuesta esperada:*
1. **Data leakage** — el scaler hace `fit` sobre todo X (incluyendo test), dejando que estadísticas del test contaminen el entrenamiento.
2. En detección de amenazas, inflará métricas artificialmente. El modelo parecerá más capaz de lo que es, y fallará en producción con datos nuevos — exactamente cuando más importa.
3. Corrección:
```python
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)   # fit SOLO en train
X_test_scaled = scaler.transform(X_test)          # transform en test
```

---

### Sección C — Diseño (40 pts)

**Diseña en pseudocódigo o diagrama textual** un `DataMonitorAgent` básico (tipo *model-based reflex agent* según AIMA 2.4) que:

1. Mantiene un modelo interno del estado del pipeline (cuántos nulos vio recientemente, tendencia)
2. Percibe el estado actual de un batch de datos entrante
3. Decide entre 3 acciones: `PASS` (datos OK), `ALERT` (posible problema), `BLOCK` (bloquear datos)
4. Actualiza su modelo interno después de cada decisión

**Criterios de evaluación:**
- [ ] El agente tiene estado interno (memoria del historial)
- [ ] La decisión depende tanto del estado actual como del historial
- [ ] Las 3 acciones están claramente definidas con sus condiciones
- [ ] El pseudocódigo puede traducirse directamente a Python

---

## ✅ Checklist de Completitud

Antes de avanzar a M02, confirma:

- [ ] Leí AIMA Ch. 1–2 y tomé notas del glosario
- [ ] Leí HOML Ch. 1–2 y ejecuté el notebook del cap. 2
- [ ] Completé los 3 ejercicios del módulo
- [ ] Resolví el test (secciones A, B y C)
- [ ] Usé el prompt de evaluación para revisar mi trabajo
- [ ] Empecé (o terminé) el Google ML Crash Course
- [ ] Puedo explicar PEAS sin mirar el libro

---

> **Siguiente módulo → M02 Agent Architectures**  
> Ahora que entiendes qué es un agente y cómo funciona ML, aprenderás los tipos formales de arquitecturas de agentes para decidir cuál usar en tu sistema.
