# 🛡️ P3 — GUARDIAN: Capstone Project
### Proyecto Final — Sistema Multi-Agente de Seguridad de Datos

> **Prerrequisitos:** Módulos M01–M08 completados · P1 y P2 aprobados  
> **Duración estimada:** 2–3 semanas adicionales  
> **Entregable final:** Sistema funcional + documentación + presentación técnica

---

## 🎯 Descripción del Sistema

**GUARDIAN** (Generic Unified Agent for Reliability, Detection, and Integrity of ANalyzed-data) es un sistema multi-agente que protege un pipeline de datos end-to-end. Detecta anomalías, identifica amenazas, toma decisiones de recuperación y despliega como servicio.

```
                          ┌──────────────────────────────────────┐
                          │           GUARDIAN System            │
                          │                                      │
  [Incoming Data] ──────► │  ┌─────────────────────────────┐   │
                          │  │    InputValidationAgent      │   │
                          │  │  (Adversarial defense M06)   │   │
                          │  └──────────┬──────────────────┘   │
                          │             │                        │
                          │  ┌──────────▼──────────────────┐   │
                          │  │       SentinelAgent          │   │
                          │  │  (Classical ML, P1 base)     │   │
                          │  └──────────┬──────────────────┘   │
                          │             │                        │
                          │  ┌──────────▼──────────────────┐   │
                          │  │     ThreatDetectorAgent      │   │
                          │  │  (Autoencoder/LSTM, M05)     │   │
                          │  └──────────┬──────────────────┘   │
                          │             │                        │
                          │  ┌──────────▼──────────────────┐   │
                          │  │     OrchestratorAgent        │   │
                          │  │  (RL-based decisions, M07)   │   │
                          │  └──────┬──────────┬───────────┘   │
                          │         │          │                 │
                          │  ┌──────▼──┐  ┌───▼──────┐        │
                          │  │Repair   │  │  Alert   │        │
                          │  │Agent    │  │  Agent   │        │
                          │  └──────┬──┘  └───┬──────┘        │
                          │         └──────────┘               │
                          │              │                      │
                          │  ┌───────────▼─────────────────┐  │
                          │  │       ReportService          │  │
                          │  │  (FastAPI + Docker, M08)     │  │
                          │  └─────────────────────────────┘  │
                          └──────────────────────────────────────┘
```

---

## 🧩 Especificación de Componentes / Component Specification

### 1. `InputValidationAgent`
**Módulo origen:** M06  
**Responsabilidad:** Primera línea de defensa — sanitiza y valida inputs antes de procesarlos

```python
class InputValidationAgent:
    """
    Valida y sanitiza datos de entrada.
    Detecta intentos de adversarial input y data poisoning.
    """
    def validate(self, data: pd.DataFrame) -> ValidationResult:
        """
        Returns:
            ValidationResult(
                is_valid: bool,
                rejected_indices: List[int],
                rejection_reasons: Dict[int, str],
                threat_level: Literal['NONE', 'LOW', 'MEDIUM', 'HIGH']
            )
        """
        pass
```

**Validaciones mínimas requeridas:**
- [ ] Detección de valores fuera de rango estadístico (>5σ de la distribución de entrenamiento)
- [ ] Detección de cambio de tipo de dato
- [ ] Detección de strings con patrones de injection (SQL-like patterns)
- [ ] Rate limiting: bloquear si llegan >X registros/segundo (posible DDoS)

---

### 2. `SentinelAgent`
**Módulo origen:** M03 (P1 — DataSentinel evolucionado)  
**Responsabilidad:** Detección de anomalías con ML clásico

```python
class SentinelAgent:
    """
    Agente detector de anomalías con modelos ML clásicos.
    Evolución del DataSentinel (P1) con capacidades de agente.
    """
    def perceive(self, data: pd.DataFrame) -> Perception:
        pass
    
    def analyze(self, perception: Perception) -> DetectionResult:
        pass
    
    def communicate(self, result: DetectionResult) -> AgentMessage:
        """Genera mensaje FIPA-like para el OrchestratorAgent"""
        pass
```

---

### 3. `ThreatDetectorAgent`
**Módulo origen:** M05  
**Responsabilidad:** Detección profunda con redes neuronales

```python
class ThreatDetectorAgent:
    """
    Agente de detección de amenazas usando deep learning.
    Usa Autoencoder para reconstrucción + LSTM para secuencias.
    """
    def __init__(self):
        self.autoencoder = None      # Para anomalías en features
        self.lstm_detector = None    # Para anomalías en secuencias temporales
    
    def detect(self, data: pd.DataFrame) -> ThreatDetectionResult:
        pass
```

---

### 4. `OrchestratorAgent`
**Módulo origen:** M04 + M07  
**Responsabilidad:** Coordinación y toma de decisiones

```python
class OrchestratorAgent:
    """
    Agente coordinador central.
    Recibe reportes de otros agentes y decide la acción óptima.
    
    Implementa Contract Net Protocol para asignar tareas de recovery.
    Usa política RL para tomar decisiones de alto nivel.
    """
    
    ACTIONS = ['PASS', 'REPAIR', 'QUARANTINE', 'ALERT', 'BLOCK']
    
    def __init__(self):
        self.rl_policy = None        # Política aprendida por RL (M07)
        self.agents = {}             # Registro de agentes conectados
        self.message_history = []    # Log de comunicaciones
    
    def receive_message(self, message: AgentMessage) -> None:
        pass
    
    def decide_action(self, state: SystemState) -> str:
        """Usa política RL para elegir acción"""
        pass
    
    def broadcast_task(self, task: Task) -> None:
        """Contract Net: anuncia tarea a agentes disponibles"""
        pass
```

---

### 5. `RepairAgent`
**Módulo origen:** M04  
**Responsabilidad:** Ejecuta acciones de recuperación de errores

```python
class RepairAgent:
    """
    Agente ejecutor de recuperación.
    Recibe tareas de reparación del OrchestratorAgent y las ejecuta.
    """
    
    REPAIR_STRATEGIES = {
        'missing_values': 'impute_with_model',
        'type_mismatch': 'coerce_or_drop',
        'duplicates': 'dedup_by_hash',
        'corruption': 'restore_from_backup',
        'anomaly': 'flag_and_isolate'
    }
    
    def bid(self, task: Task) -> float:
        """Contract Net: hace bid para aceptar la tarea"""
        pass
    
    def execute(self, task: Task) -> RepairResult:
        pass
```

---

### 6. `ReportService`
**Módulo origen:** M08  
**Responsabilidad:** API REST para exponer el sistema

```python
# main.py — FastAPI application
from fastapi import FastAPI
from pydantic import BaseModel
import pandas as pd

app = FastAPI(title="GUARDIAN API", version="1.0.0")

class DataPayload(BaseModel):
    data: list           # Lista de registros (dicts)
    mode: str = "full"   # "full" | "fast" | "deep"

class AnalysisResponse(BaseModel):
    status: str
    threat_level: str
    anomalies_detected: int
    anomaly_rate: float
    actions_taken: list
    report: str
    processing_time_ms: float

@app.post("/analyze", response_model=AnalysisResponse)
async def analyze_data(payload: DataPayload):
    """
    Endpoint principal: recibe datos, ejecuta el pipeline GUARDIAN,
    retorna análisis completo.
    """
    pass

@app.get("/health")
async def health_check():
    return {"status": "ok", "agents": ["sentinel", "threat", "orchestrator"]}

@app.get("/metrics")
async def get_metrics():
    """Retorna métricas del sistema: detecciones, falsos positivos, uptime"""
    pass
```

---

## 📁 Estructura del Proyecto / Project Structure

```
projects/P3_capstone/
│
├── README.md                    ← Este archivo
├── ARCHITECTURE.md              ← Decisiones de diseño documentadas
│
├── guardian/                    ← Paquete principal
│   ├── __init__.py
│   ├── agents/
│   │   ├── __init__.py
│   │   ├── input_validation.py
│   │   ├── sentinel.py
│   │   ├── threat_detector.py
│   │   ├── orchestrator.py
│   │   └── repair.py
│   ├── messaging/
│   │   ├── __init__.py
│   │   ├── messages.py          ← Tipos de mensajes FIPA-like
│   │   └── protocol.py          ← Contract Net implementation
│   ├── models/
│   │   ├── __init__.py
│   │   ├── anomaly_models.py    ← ML clásico (P1 evolved)
│   │   └── deep_models.py       ← Autoencoder, LSTM
│   └── api/
│       ├── __init__.py
│       └── main.py              ← FastAPI app
│
├── training/
│   ├── train_sentinel.py        ← Entrena modelos clásicos
│   ├── train_deep_detector.py   ← Entrena deep learning
│   └── train_rl_agent.py        ← Entrena política RL
│
├── tests/
│   ├── test_agents.py
│   ├── test_api.py
│   └── test_integration.py      ← Test end-to-end
│
├── notebooks/
│   └── demo.ipynb               ← Demo interactivo del sistema
│
├── docker/
│   ├── Dockerfile
│   └── docker-compose.yml
│
└── requirements.txt
```

---

## 📨 Protocolo de Comunicación / Communication Protocol

Todos los mensajes entre agentes siguen este formato FIPA-like:

```python
@dataclass
class AgentMessage:
    sender: str           # Nombre del agente origen
    receiver: str         # Nombre del agente destino ("orchestrator", "all", etc.)
    performative: str     # Tipo de acto: "INFORM", "REQUEST", "PROPOSE", "ACCEPT", "REJECT"
    content: dict         # Contenido del mensaje
    timestamp: float      # Unix timestamp
    conversation_id: str  # ID para rastrear conversaciones multi-turno
    
# Ejemplos:
sentinel_to_orchestrator = AgentMessage(
    sender="sentinel",
    receiver="orchestrator",
    performative="INFORM",
    content={
        "type": "anomaly_detected",
        "anomaly_count": 5,
        "confidence": 0.87,
        "affected_indices": [12, 45, 67, 89, 123]
    },
    timestamp=time.time(),
    conversation_id="batch-2024-001"
)

orchestrator_to_repair = AgentMessage(
    sender="orchestrator",
    receiver="repair",
    performative="REQUEST",
    content={
        "type": "repair_task",
        "strategy": "impute_with_model",
        "target_indices": [12, 45, 67, 89, 123],
        "priority": "HIGH"
    },
    timestamp=time.time(),
    conversation_id="batch-2024-001"
)
```

---

## 🐳 Docker Setup

```dockerfile
# Dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY guardian/ ./guardian/
COPY models/ ./models/

EXPOSE 8000

CMD ["uvicorn", "guardian.api.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

```yaml
# docker-compose.yml
version: '3.8'

services:
  guardian-api:
    build: .
    ports:
      - "8000:8000"
    volumes:
      - ./models:/app/models     # Modelos entrenados
      - ./logs:/app/logs          # Logs del sistema
    environment:
      - GUARDIAN_LOG_LEVEL=INFO
      - GUARDIAN_CONTAMINATION=0.05
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
```

---

## 🏆 Rúbrica de Evaluación / Evaluation Rubric

### Puntuación total: 100 puntos

| Área | Puntos | Criterios |
|------|--------|-----------|
| **Arquitectura multi-agente** | 25 | Agentes con roles claros, comunicación FIPA-like, Contract Net implementado |
| **Detección de anomalías** | 20 | ≥3 tipos de anomalías detectadas, métricas documentadas (F1, AUC) |
| **Integración deep learning** | 15 | Autoencoder o LSTM funcionando, comparado vs. clásico |
| **Defensa adversarial** | 10 | ≥1 tipo de ataque defendido, InputValidationAgent funcional |
| **RL en Orchestrator** | 10 | Política aprendida, comparada vs. reglas manuales |
| **API + Docker** | 10 | API funcional, Docker compose levanta el sistema |
| **Documentación** | 10 | ARCHITECTURE.md, docstrings, notebook demo |

### Calificación final:
- 90–100: 🥇 Excelente — listo para portfolio profesional
- 75–89: 🥈 Bueno — funcional con áreas de mejora
- 60–74: 🥉 Suficiente — componentes principales funcionan
- <60: 🔄 Requiere revisión — vuelve a los módulos con debilidades

---

## 📝 Entregables / Deliverables

1. **Código** — repositorio GitHub con todo el proyecto
2. **`ARCHITECTURE.md`** — documento explicando las decisiones de diseño:
   - ¿Por qué elegiste cada algoritmo?
   - ¿Qué compromisos (tradeoffs) hiciste?
   - ¿Qué mejorarías con más tiempo?
3. **`demo.ipynb`** — notebook que muestra el sistema en acción con datos de ejemplo
4. **`README.md` del proyecto** — instrucciones para correr el sistema con Docker

---

## 🎤 Presentación Técnica (Opcional pero recomendada)

Prepara una explicación de 10 minutos que cubra:
1. Problema que resuelve GUARDIAN (2 min)
2. Arquitectura del sistema y decisiones clave (3 min)
3. Demo en vivo con el notebook (3 min)
4. Limitaciones y próximos pasos (2 min)

*Practica explicarlo como si se lo presentaras a un equipo de ingeniería que va a usar tu sistema en producción.*

---

> **¡Felicidades!** Al completar este proyecto habrás construido un sistema completo que integra ML clásico, deep learning, sistemas multi-agente, defensa adversarial y despliegue en producción. Ese es exactamente el tipo de proyecto que diferencia a un practicante de un profesional.
