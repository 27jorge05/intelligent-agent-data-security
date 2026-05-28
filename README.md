# 🤖 Intelligent Agent for Data Loss & Security Management
### Roadmap de Aprendizaje · Learning Roadmap

> **Tema / Topic:** Agente inteligente multi-agente enfocado en pérdida de datos, gestión de errores y seguridad de pipelines con detección de amenazas mediante ML.
> 
> **Nivel de entrada / Entry level:** Python intermedio (pandas, numpy, APIs)  
> **Dedicación / Time commitment:** 5–10 horas por semana  
> **Duración estimada / Estimated duration:** ~6 meses (25 semanas)  
> **Idioma / Language:** Bilingüe 🇪🇸 / 🇬🇧

---

## 📚 Recursos Base / Core Resources

| Abreviatura | Libro |
|---|---|
| **HOML** | *Hands-On Machine Learning with Scikit-Learn, Keras & TensorFlow* – Aurélien Géron |
| **MAS** | *An Introduction to MultiAgent Systems* – Michael Wooldridge |
| **AIMA** | *Artificial Intelligence: A Modern Approach* (4th Ed.) – Russell & Norvig |
| **PCV** | *Programming Computer Vision with Python* – Jan Erik Solem |

---

## 🗺️ Vista General del Roadmap / Roadmap Overview

```
FASE 1: FUNDAMENTOS        FASE 2: AGENTES          FASE 3: ML AVANZADO
───────────────────        ───────────────          ─────────────────────
M01 · Foundations    →    M02 · Architectures  →   M03 · Anomaly Detection
M04 · MultiAgents    →    M05 · Deep Learning  →   M06 · Adversarial ML
                                                     M07 · RL Agents
                                                     M08 · Deployment
                                                          ↓
                                              🎯 PROYECTO FINAL CAPSTONE
```

---

## 🏗️ Arquitectura del Repositorio / Repo Architecture

```
intelligent-agent-data-security/
│
├── README.md                        ← Este archivo / This file
│
├── modules/
│   ├── M01_foundations/
│   │   ├── README.md                ← Guía del módulo
│   │   ├── exercises/               ← Ejercicios prácticos (.ipynb)
│   │   └── tests/                   ← Tests de evaluación (.md)
│   ├── M02_agent_architectures/
│   ├── M03_ml_anomaly_detection/
│   ├── M04_multiagent_systems/
│   ├── M05_deep_learning_security/
│   ├── M06_adversarial_ml/
│   ├── M07_reinforcement_learning/
│   └── M08_deployment/
│
├── projects/
│   ├── P1_data_sentinel/            ← Proyecto 1 (fin M03)
│   ├── P2_multiagent_recovery/      ← Proyecto 2 (fin M05)
│   └── P3_capstone/                 ← Proyecto Final (fin M08)
│
└── resources/
    ├── certifications.md
    └── prompts/
        ├── eval_prompt_template.md
        └── feedback_prompt_template.md
```

---

## 📋 Módulos de Aprendizaje / Learning Modules

---

### 🟢 M01 · Foundations of AI & ML
**Duración:** 2 semanas | **Horas totales:** 10–20h

**Objetivo:** Establecer el vocabulario formal de IA, agentes y ML antes de codear.

#### 📖 Capítulos a leer / Chapters to read

| Libro | Capítulo | Tema |
|-------|----------|------|
| AIMA | Ch. 1 | What is AI? — tipos de IA, historia, riesgos |
| AIMA | Ch. 2 | Intelligent Agents — entornos, racionalidad, PEAS |
| HOML | Ch. 1 | The ML Landscape — tipos de sistemas ML |
| HOML | Ch. 2 | End-to-End ML Project — pipeline completo |

#### 💡 Conceptos clave / Key concepts
- `PEAS framework` · `Agent / Environment` · `Rationality`
- `Supervised / Unsupervised / Reinforcement Learning`
- `Overfitting · Underfitting · Cross-validation`
- `Data pipeline · Feature scaling · Train/test split`

#### 🛠️ Ejercicios sugeridos / Suggested exercises
1. **[Teórico]** Dibuja un diagrama PEAS para un agente que detecta errores en un CSV. ¿Cuál es su entorno? ¿Sus actuadores?
2. **[Código]** Ejecuta el pipeline del Cap. 2 de HOML con el dataset California Housing. Documenta cada paso con comentarios en español.
3. **[Reflexión]** Escribe 3 diferencias entre un agente reactivo y uno deliberativo usando ejemplos de seguridad de datos.

#### 🧪 Test del módulo
> Ver `modules/M01_foundations/tests/M01_test.md`  
> Prompt de evaluación: `resources/prompts/eval_prompt_template.md`

---

### 🟢 M02 · Agent Architectures
**Duración:** 3 semanas | **Horas totales:** 15–30h

**Objetivo:** Entender formalmente los tipos de agentes inteligentes y cuál usar para gestión de errores.

#### 📖 Capítulos a leer / Chapters to read

| Libro | Capítulo | Tema |
|-------|----------|------|
| MAS | Ch. 2 | Intelligent Agents — entornos, arquitecturas abstractas |
| MAS | Ch. 3 | Deductive Reasoning Agents — agentes como theorem provers |
| MAS | Ch. 4 | Practical Reasoning Agents — BDI, HOMER, PRS |
| MAS | Ch. 5 | Reactive and Hybrid Agents — Brooks, subsumption, InteRRaP |
| AIMA | Ch. 2.4 | The Structure of Agents — tipos de agentes (simple reflex, model-based, goal-based, utility-based) |

#### 💡 Conceptos clave / Key concepts
- `BDI (Beliefs, Desires, Intentions)` · `Deliberation vs Means-Ends Reasoning`
- `Reactive vs Deliberative vs Hybrid` · `Subsumption Architecture`
- `Agent loop: perceive → reason → act`
- `Knowledge base · World model`

#### 🛠️ Ejercicios sugeridos / Suggested exercises
1. **[Teórico]** Completa la tabla comparativa de arquitecturas (Reactivo / Deliberativo / Híbrido / BDI) para un caso de error en datos.
2. **[Código]** Implementa en Python un agente BDI básico con clases `Belief`, `Desire`, `Intention` que monitoree un archivo CSV e informe errores encontrados.
3. **[Análisis]** Lee el cap. 4 de MAS y responde: ¿Qué tipo de agente elegiría para recuperación automática de errores? Justifica con 3 argumentos.

#### 🧪 Test del módulo
> **Demo obligatoria:** El agente BDI del ejercicio 2 debe correr sin errores y detectar al menos: valores nulos, tipos incorrectos y duplicados.

---

### 🟡 M03 · ML for Anomaly Detection
**Duración:** 4 semanas | **Horas totales:** 20–40h

**Objetivo:** Usar ML clásico para detectar pérdida de datos, anomalías y comportamientos erróneos.

#### 📖 Capítulos a leer / Chapters to read

| Libro | Capítulo | Tema |
|-------|----------|------|
| HOML | Ch. 3 | Classification — métricas, confusion matrix, precision/recall |
| HOML | Ch. 4 | Training Models — Gradient Descent, regularización |
| HOML | Ch. 7 | Ensemble Learning — Random Forests, Gradient Boosting |
| HOML | Ch. 9 | Unsupervised Learning — K-Means, DBSCAN, **Gaussian Mixtures para Anomaly Detection** |
| AIMA | Ch. 12 | Quantifying Uncertainty — probabilidad, Bayes |
| AIMA | Ch. 19.2–19.4 | Supervised Learning, Decision Trees, Model Selection |

#### 💡 Conceptos clave / Key concepts
- `Anomaly Detection · Novelty Detection · Outlier`
- `Confusion Matrix · F1-Score · ROC/AUC`
- `Isolation Forest · One-Class SVM · Gaussian Mixture Models (GMM)`
- `Unsupervised anomaly detection en pipelines`

#### 🛠️ Ejercicios sugeridos / Suggested exercises
1. **[Código]** Usa `IsolationForest` de scikit-learn sobre un dataset con errores inyectados artificialmente. Evalúa con precision/recall.
2. **[Código]** Implementa detección de anomalías con `GaussianMixture` (HOML Ch. 9). Compara con Isolation Forest.
3. **[Pipeline]** Construye un `Pipeline` de scikit-learn que: limpie datos → extraiga features → detecte anomalías → genere reporte.
4. **[Análisis]** Documenta qué tipo de "pérdida de datos" detecta mejor cada algoritmo (corrupción vs. valores faltantes vs. drift).

#### 🧪 Test del módulo — 🎯 Proyecto P1: Data Sentinel
> **Proyecto 1:** Construye un `DataSentinel` — clase Python que recibe un DataFrame, ejecuta 3 detectores de anomalías en paralelo y retorna un informe estructurado con nivel de confianza por tipo de error.  
> Ver `projects/P1_data_sentinel/`

---

### 🟡 M04 · Multi-Agent Systems for Error Recovery
**Duración:** 4 semanas | **Horas totales:** 20–40h

**Objetivo:** Diseñar sistemas donde múltiples agentes colaboran para detectar, reportar y recuperarse de errores.

#### 📖 Capítulos a leer / Chapters to read

| Libro | Capítulo | Tema |
|-------|----------|------|
| MAS | Ch. 6 | Multiagent Interactions — utilidades, Nash, dilema del prisionero |
| MAS | Ch. 7 | Reaching Agreements — mecanismos, negociación, subastas |
| MAS | Ch. 8 | Communication — Speech Acts, KQML, FIPA ACL |
| MAS | Ch. 9 | Working Together — Contract Net, task sharing, coordinación |
| AIMA | Ch. 17 | Multiagent Decision Making — game theory, cooperative agents |

#### 💡 Conceptos clave / Key concepts
- `Contract Net Protocol · Task Sharing · Result Sharing`
- `Speech Acts · FIPA ACL · Agent Communication`
- `Nash Equilibrium · Cooperative vs Competitive agents`
- `Coordination · Joint intentions · Partial global planning`

#### 🛠️ Ejercicios sugeridos / Suggested exercises
1. **[Teórico]** Diseña (en papel/diagrama) un sistema multi-agente para monitorear un pipeline de datos. Define: roles de agentes, protocolo de comunicación, quién decide cuándo hacer recovery.
2. **[Código]** Implementa un `Contract Net Protocol` simplificado en Python: un Manager Agent anuncia una tarea de error-recovery, y 3 Worker Agents hacen bid para tomarla.
3. **[Código]** Extiende el ejercicio anterior: los agentes reportan via mensajes FIPA-like (dict con `sender`, `receiver`, `performative`, `content`).
4. **[Integración]** Conecta el `DataSentinel` (P1) como agente sensor dentro del sistema multi-agente.

#### 🧪 Test del módulo
> **Demo:** El sistema debe mostrar: Agent A detecta error → notifica a Manager → Manager asigna recovery a Agent B → Agent B ejecuta corrección → confirma resultado.

---

### 🔴 M05 · Deep Learning for Threat Detection
**Duración:** 4 semanas | **Horas totales:** 20–40h

**Objetivo:** Usar redes neuronales para detectar amenazas complejas en datos secuenciales y estructurados.

#### 📖 Capítulos a leer / Chapters to read

| Libro | Capítulo | Tema |
|-------|----------|------|
| HOML | Ch. 10 | Intro to ANNs with Keras — MLP, Sequential/Functional API |
| HOML | Ch. 11 | Training Deep NNs — vanishing gradients, batch norm, dropout |
| HOML | Ch. 13 | Loading & Preprocessing Data with TF — Data API, TFRecord |
| HOML | Ch. 15 | RNNs & CNNs for Sequences — detección en series de tiempo |
| AIMA | Ch. 22 | Deep Learning — CNNs, RNNs, transfer learning |

#### 💡 Conceptos clave / Key concepts
- `Autoencoder para anomaly detection` · `Reconstruction error`
- `LSTM para detección de anomalías en secuencias`
- `tf.data pipeline` · `TFRecord` · `Prefetching`
- `Transfer Learning para detección de amenazas`

#### 🛠️ Ejercicios sugeridos / Suggested exercises
1. **[Código]** Implementa un **Autoencoder** con Keras que aprenda la distribución "normal" de logs de sistema y detecte logs anómalos por alto reconstruction error.
2. **[Código]** Usa un **LSTM** para detectar secuencias de eventos sospechosos en un log de acceso a datos (simula ataques con patrones).
3. **[Pipeline TF]** Construye un pipeline `tf.data` completo: carga → preprocesamiento → batch → prefetch → modelo.
4. **[Comparación]** Compara Autoencoder vs. Isolation Forest vs. GMM en el mismo dataset. ¿Cuándo gana cada uno?

#### 🧪 Test del módulo — 🎯 Proyecto P2: MultiAgent Recovery System
> **Proyecto 2:** Sistema multi-agente donde un `ThreatDetector Agent` (deep learning) y un `ClassicDetector Agent` (ML clásico) colaboran. Un `OrchestratorAgent` decide cuál crecer según confianza. Genera reporte final.  
> Ver `projects/P2_multiagent_recovery/`

---

### 🔴 M06 · Adversarial ML & Data Security
**Duración:** 3 semanas | **Horas totales:** 15–30h

**Objetivo:** Entender cómo los modelos ML pueden ser atacados y cómo construir defensas.

#### 📖 Capítulos a leer / Chapters to read

| Libro | Capítulo | Tema |
|-------|----------|------|
| HOML | Ch. 3 (Error Analysis) | Análisis profundo de errores del modelo |
| HOML | Ch. 11 (Regularization) | Dropout, L1/L2 como defensa contra overfitting/poisoning |
| HOML | Ch. 17 | Autoencoders & GANs — generación y detección de datos falsos |
| AIMA | Ch. 28 | Ethics, Risks and Safety of AI |
| AIMA | Ch. 22.5 | Generalization (adversarial robustness) |

#### 💡 Conceptos clave / Key concepts
- `Data Poisoning · Model Evasion · Model Extraction`
- `Adversarial Examples · FGSM (Fast Gradient Sign Method)`
- `Robustness · Certified Defenses`
- `Privacy in ML: Differential Privacy · Federated Learning`
- `AI Safety y auditoría de modelos`

#### 🛠️ Ejercicios sugeridos / Suggested exercises
1. **[Teórico]** Mapea los 4 tipos de ataque adversarial (poisoning, evasion, extraction, inference) a escenarios reales de pérdida de datos.
2. **[Código]** Genera ejemplos adversariales básicos con `Foolbox` o manualmente con FGSM. Evalúa el impacto en el modelo del M05.
3. **[Código]** Implementa una capa de `InputValidationAgent` que sanitize y valide inputs antes de pasarlos al modelo.
4. **[Análisis]** Escribe un threat model: ¿qué actores podrían atacar tu pipeline de datos? ¿qué defensa implementarías para cada uno?

#### 🧪 Test del módulo
> **Entregable:** Documento `threat_model.md` + código de `InputValidationAgent` con al menos 3 validaciones implementadas.

---

### 🔴 M07 · Reinforcement Learning for Autonomous Recovery
**Duración:** 3 semanas | **Horas totales:** 15–30h

**Objetivo:** Usar RL para que el agente aprenda a tomar decisiones de recuperación óptimas por sí mismo.

#### 📖 Capítulos a leer / Chapters to read

| Libro | Capítulo | Tema |
|-------|----------|------|
| HOML | Ch. 18 | Reinforcement Learning — OpenAI Gym, Policy Gradients, DQN |
| AIMA | Ch. 16 | Making Complex Decisions — MDPs, algoritmos |
| AIMA | Ch. 23 | Reinforcement Learning — Q-Learning, policy search |
| MAS | Ch. 4 | Practical Reasoning Agents — HOMER, PRS (como contexto de planificación) |

#### 💡 Conceptos clave / Key concepts
- `MDP (Markov Decision Process)` · `States · Actions · Rewards`
- `Q-Learning · Deep Q-Learning (DQN)`
- `Policy · Value Function · Exploration vs Exploitation`
- `Custom Gym Environment` para simulación de errores de datos

#### 🛠️ Ejercicios sugeridos / Suggested exercises
1. **[Código]** Crea un `gym.Env` personalizado que simule un pipeline con errores: el agente RL debe decidir qué acción tomar (ignorar / reintentar / escalar / reparar).
2. **[Código]** Entrena un agente `DQN` básico en tu entorno custom. Gráfica la curva de reward a lo largo del tiempo.
3. **[Integración]** El agente RL reemplaza el `OrchestratorAgent` del P2. Compara: ¿el agente aprendido toma mejores decisiones que las reglas manuales?

#### 🧪 Test del módulo
> **Demo:** Video o GIF del agente RL tomando decisiones en el entorno custom. El reward promedio debe mejorar >20% vs. política aleatoria.

---

### 🟣 M08 · Deployment & Monitoring
**Duración:** 2 semanas | **Horas totales:** 10–20h

**Objetivo:** Empaquetar y desplegar el sistema como servicio, con monitoreo en producción.

#### 📖 Capítulos a leer / Chapters to read

| Libro | Capítulo | Tema |
|-------|----------|------|
| HOML | Ch. 19 | Training and Deploying TF Models at Scale — TF Serving, GCP |
| AIMA | Ch. 29 | The Future of AI — arquitecturas de sistemas de IA |

#### 🛠️ Ejercicios sugeridos / Suggested exercises
1. **[Código]** Empaqueta el sistema en una API REST con `FastAPI`. Endpoint: `POST /analyze` recibe JSON con datos → retorna reporte de anomalías.
2. **[Docker]** Dockeriza el servicio. `Dockerfile` + `docker-compose.yml` con el agente corriendo.
3. **[Monitoreo]** Añade logging estructurado (JSON logs) al sistema. El `OrchestratorAgent` debe registrar cada decisión con timestamp, tipo de error, acción tomada, resultado.

#### 🧪 Test del módulo — 🎯 Proyecto Final P3
> Ver siguiente sección ↓

---

## 🏆 Proyecto Final Capstone / Final Capstone Project

### 🛡️ GUARDIAN: Multi-Agent Data Security System

**Descripción:**  
Sistema completo de agentes inteligentes que protege un pipeline de datos end-to-end.

```
┌─────────────────────────────────────────────────────────┐
│                    GUARDIAN System                      │
│                                                         │
│  [DataStream]──→[SentinelAgent]──→[ThreatDetector]     │
│                       │                   │             │
│                       └──→[Orchestrator]←─┘             │
│                               │                         │
│                    ┌──────────┼──────────┐              │
│                    ↓          ↓          ↓              │
│             [RepairAgent] [AlertAgent] [RLAgent]        │
│                    │          │          │              │
│                    └──────────┴──────────┘              │
│                               │                         │
│                        [ReportService]                  │
│                        (FastAPI + Docker)               │
└─────────────────────────────────────────────────────────┘
```

**Componentes requeridos:**
- `SentinelAgent` — Detección clásica de anomalías (M03)
- `ThreatDetectorAgent` — Deep learning (Autoencoder/LSTM) (M05)
- `InputValidationAgent` — Defensa adversarial (M06)
- `OrchestratorAgent` — RL-based decision making (M07)
- `RepairAgent` — Recuperación automática de errores (M04)
- `ReportService` — API REST desplegable (M08)

**Criterios de éxito:**
- [ ] El sistema detecta ≥3 tipos distintos de anomalías
- [ ] Los agentes se comunican con protocolo FIPA-like
- [ ] El `OrchestratorAgent` usa política aprendida por RL
- [ ] Existe defensa ante al menos 1 tipo de ataque adversarial
- [ ] API REST funcional con endpoint de análisis
- [ ] Docker compose ejecuta todo el sistema
- [ ] README del proyecto documenta arquitectura y decisiones de diseño

> Ver `projects/P3_capstone/` para template y rúbrica detallada.

---

## 🎓 Certificaciones / Certifications

> Solo gratuitas o con descuento estudiantil / Free or student-discounted only

| Certificación | Proveedor | Costo | Relevancia | Link |
|--------------|-----------|-------|------------|------|
| **Machine Learning Crash Course** | Google | 🆓 Gratis | ML foundations | [developers.google.com/ml-crash-course](https://developers.google.com/machine-learning/crash-course) |
| **Deep Learning Specialization** (audit) | DeepLearning.AI / Coursera | 🆓 Audit gratis | Deep Learning M05 | [coursera.org](https://www.coursera.org/specializations/deep-learning) |
| **ML with Python** | Kaggle | 🆓 Gratis | Scikit-learn práctico | [kaggle.com/learn](https://www.kaggle.com/learn) |
| **Intro to AI Ethics** | Kaggle | 🆓 Gratis | M06 Adversarial/Ethics | [kaggle.com/learn](https://www.kaggle.com/learn/intro-to-ai-ethics) |
| **fast.ai Practical Deep Learning** | fast.ai | 🆓 Gratis | DL hands-on M05 | [fast.ai](https://www.fast.ai) |
| **AI for Everyone** | DeepLearning.AI | 🆓 Audit gratis | Contexto general | [coursera.org](https://www.coursera.org/learn/ai-for-everyone) |
| **Microsoft AI-900** (learning paths) | Microsoft | 🆓 Paths gratis / examen ~$165 | IA fundamentos | [learn.microsoft.com](https://learn.microsoft.com/certifications/azure-ai-fundamentals/) |
| **TensorFlow Developer Certificate** | Google | 💰 $100 (descuento disponible) | TF avanzado M05/M08 | [tensorflow.org/certificate](https://www.tensorflow.org/certificate) |

**Orden recomendado:**
1. ML Crash Course (Google) → durante M01-M03
2. Kaggle ML/Deep Learning → durante M03-M05
3. fast.ai → durante M05
4. AI Ethics (Kaggle) → durante M06
5. Deep Learning Specialization audit → después de M05

---

## 📅 Cronograma Sugerido / Suggested Schedule

```
Semanas  1-2  │ M01 Foundations
Semanas  3-5  │ M02 Agent Architectures
Semanas  6-9  │ M03 ML Anomaly Detection  ──→ Proyecto P1
Semanas 10-13 │ M04 MultiAgent Systems
Semanas 14-17 │ M05 Deep Learning Security ──→ Proyecto P2
Semanas 18-20 │ M06 Adversarial ML
Semanas 21-23 │ M07 Reinforcement Learning
Semanas 24-25 │ M08 Deployment             ──→ Proyecto P3 (Capstone)
```

---

## 🤖 Prompts para IA / AI Prompts

> Todos los prompts de evaluación están en `resources/prompts/`
> - `eval_prompt_template.md` — Para que la IA evalúe tus ejercicios
> - `feedback_prompt_template.md` — Para que la IA dé feedback y cree prácticas nuevas

---

## ✅ Progreso / Progress Tracker

Actualiza esta tabla conforme avances:

| Módulo | Estado | Ejercicios | Test | Certificación |
|--------|--------|------------|------|---------------|
| M01 Foundations | ⬜ Pendiente | 0/3 | ⬜ | ML Crash Course |
| M02 Agent Architectures | ⬜ Pendiente | 0/3 | ⬜ | — |
| M03 Anomaly Detection | ⬜ Pendiente | 0/4 | ⬜ P1 | Kaggle ML |
| M04 MultiAgent Systems | ⬜ Pendiente | 0/4 | ⬜ | — |
| M05 Deep Learning | ⬜ Pendiente | 0/4 | ⬜ P2 | fast.ai |
| M06 Adversarial ML | ⬜ Pendiente | 0/4 | ⬜ | AI Ethics |
| M07 RL Agents | ⬜ Pendiente | 0/3 | ⬜ | DL Specialization |
| M08 Deployment | ⬜ Pendiente | 0/3 | ⬜ P3 | TF Certificate |

---

*Roadmap generado con asistencia de IA · Última revisión: Mayo 2026*
