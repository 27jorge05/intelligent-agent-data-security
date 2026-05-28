# M04 · Multi-Agent Systems for Error Recovery
### Módulo 4 — Sistemas Multi-Agente para Recuperación de Errores

> **Duración:** 4 semanas | **Horas:** 20–40h  
> **Libros:** MAS Ch. 6–9 · AIMA Ch. 17  
> **Prerrequisito:** Proyecto P1 (DataSentinel) completado

---

## 🎯 Objetivo del Módulo

Al terminar este módulo podrás:
- Diseñar sistemas donde agentes autónomos cooperan para manejar errores
- Implementar el **Contract Net Protocol** para asignación de tareas de recovery
- Hacer que agentes se comuniquen con un protocolo estructurado (FIPA-like)
- Integrar el DataSentinel (P1) como agente dentro de un sistema coordinado

---

## 📖 Guía de Lectura / Reading Guide

### Semana 1
| Día | Lectura | Tema central |
|-----|---------|-------------|
| 1–2 | MAS Ch. 6: Multiagent Interactions (pp. 105–125) | Utilidades, Nash, tipos de interacción |
| 3–4 | MAS Ch. 7: Reaching Agreements (pp. 129–161) | Negociación, subastas, mecanismos |
| 5   | AIMA Ch. 17.1–17.2: Multiagent Decision Making | Game theory para agentes |

### Semana 2
| Día | Lectura | Tema central |
|-----|---------|-------------|
| 1–2 | MAS Ch. 8: Communication (pp. 163–183) | Speech Acts, KQML, FIPA ACL |
| 3–5 | MAS Ch. 9: Working Together (pp. 189–213) | Contract Net, task sharing, coordinación |

### Semanas 3–4
Ejercicios y Proyecto P2 (preparación)

---

## 🔑 Conceptos Clave / Key Concepts

### El Contract Net Protocol (CNP) — concepto central del módulo

```
Flujo formal del Contract Net Protocol:

  Manager Agent                    Worker Agents (1..n)
  ─────────────                    ────────────────────
  
  1. ANNOUNCE ──────────────────► Reciben anuncio de tarea
     (task announcement)
  
  2. Espera bids...  ◄─────────── BID (o no-bid)
                                   (propuesta con costo/capacidad)
  
  3. Evalúa bids
     Elige el mejor
  
  4. AWARD ─────────────────────► Agente ganador recibe tarea
     (a ganador)           
     REJECT ────────────────────► Resto reciben rechazo
  
  5. Espera resultado ◄─────────── REPORT (resultado de la tarea)
  
  Ref: MAS Ch. 9.2.1, pp. 194–197
```

### Speech Acts formales (FIPA)

| Performativa | Significado | Ejemplo en gestión de errores |
|-------------|-------------|-------------------------------|
| `INFORM` | Te digo algo que creo verdadero | "Detecté 5 anomalías con confianza 0.87" |
| `REQUEST` | Te pido que hagas algo | "Por favor repara los registros 12, 45, 67" |
| `PROPOSE` | Te propongo un acuerdo | "Puedo completar esa tarea en 200ms" |
| `ACCEPT_PROPOSAL` | Acepto tu propuesta | "Adjudicado a RepairAgent-2" |
| `REJECT_PROPOSAL` | Rechazo tu propuesta | "Tarea asignada a otro agente" |
| `FAILURE` | No pude completar la tarea | "Error: backup no disponible" |
| `CONFIRM` | Confirmo que recibí/hice algo | "Reparación completada exitosamente" |

---

## 🛠️ Ejercicios / Exercises

### Ejercicio 1 — Diseño del Sistema Multi-Agente (Teórico)
**Tipo:** Análisis y diseño | **Tiempo:** 45 min  
**Archivo:** `exercises/E01_system_design.md`

**Tarea:**  
Diseña (sin código) el sistema multi-agente para gestión de errores en un pipeline de datos.

Crea un documento con:

**1. Catálogo de agentes:**
```
Para cada agente define:
- Nombre y rol
- Beliefs (qué sabe/observa)
- Desires (su objetivo)
- Intentions (qué acciones puede tomar)
- Con quién se comunica y cómo
```

**2. Diagrama de flujo de mensajes:**  
Dibuja (texto art o descripción) el flujo cuando se detecta un error crítico:  
¿Quién notifica a quién? ¿Qué mensajes se intercambian? ¿Cómo se resuelve?

**3. Análisis de fallos:**  
¿Qué pasa si el RepairAgent falla durante la reparación? ¿Cómo diseñarías la recuperación del sistema ante fallo de un agente?

---

### Ejercicio 2 — Contract Net Protocol en Python
**Tipo:** Código | **Tiempo:** 90–120 min  
**Archivo:** `exercises/E02_contract_net.py`

```python
import time
import random
from dataclasses import dataclass, field
from typing import List, Optional
from enum import Enum

# ─────────────────────────────────────────────
# TIPOS DE DATOS / DATA TYPES
# ─────────────────────────────────────────────

class Performative(Enum):
    INFORM = "INFORM"
    REQUEST = "REQUEST"
    PROPOSE = "PROPOSE"
    ACCEPT_PROPOSAL = "ACCEPT_PROPOSAL"
    REJECT_PROPOSAL = "REJECT_PROPOSAL"
    FAILURE = "FAILURE"
    CONFIRM = "CONFIRM"

@dataclass
class AgentMessage:
    sender: str
    receiver: str
    performative: Performative
    content: dict
    timestamp: float = field(default_factory=time.time)
    conversation_id: str = ""

@dataclass
class RepairTask:
    task_id: str
    error_type: str          # 'missing_values', 'corruption', 'duplicates'
    affected_records: int
    priority: str            # 'LOW', 'MEDIUM', 'HIGH', 'CRITICAL'
    deadline_ms: float       # Tiempo máximo para completar

@dataclass
class Bid:
    agent_id: str
    task_id: str
    estimated_time_ms: float
    confidence: float        # 0-1: qué tan seguro está de poder hacerlo
    strategy: str            # qué método usará para reparar

# ─────────────────────────────────────────────
# AGENTES
# ─────────────────────────────────────────────

class ManagerAgent:
    """
    Agente gestor que implementa el Contract Net Protocol.
    Anuncia tareas de reparación y adjudica al mejor postor.
    """
    
    def __init__(self, agent_id: str):
        self.agent_id = agent_id
        self.worker_agents: List['WorkerAgent'] = []
        self.active_tasks: dict = {}
        self.message_log: List[AgentMessage] = []
    
    def register_worker(self, worker: 'WorkerAgent'):
        """Registra un agente worker disponible"""
        self.worker_agents.append(worker)
        print(f"[{self.agent_id}] Worker registrado: {worker.agent_id}")
    
    def announce_task(self, task: RepairTask) -> Optional[str]:
        """
        Fase 1 del CNP: Anuncia la tarea a todos los workers.
        Retorna el ID del agente al que se adjudicó, o None si nadie puede.
        """
        print(f"\n[{self.agent_id}] 📢 Anunciando tarea: {task.task_id}")
        print(f"  → Tipo: {task.error_type} | Records: {task.affected_records} | Prioridad: {task.priority}")
        
        # TODO: Envía mensaje ANNOUNCE a todos los workers
        announcement = AgentMessage(
            sender=self.agent_id,
            receiver="all",
            performative=Performative.REQUEST,
            content={
                "type": "call_for_proposals",
                "task": task.__dict__
            },
            conversation_id=task.task_id
        )
        self._log_message(announcement)
        
        # TODO: Recopila bids de los workers
        bids = []
        for worker in self.worker_agents:
            bid = worker.evaluate_task(task, self.agent_id)
            if bid:
                bids.append(bid)
                print(f"  ← Bid de {bid.agent_id}: {bid.estimated_time_ms:.0f}ms, confianza: {bid.confidence:.2f}")
        
        if not bids:
            print(f"  ⚠️ Ningún agente hizo bid para la tarea {task.task_id}")
            return None
        
        # TODO: Implementa la lógica de selección del mejor bid
        # Criterio: maximize(confidence) con constraint(estimated_time_ms < deadline)
        winner = self._select_winner(bids, task)
        
        # TODO: Envía ACCEPT al ganador y REJECT al resto
        for bid in bids:
            if bid.agent_id == winner.agent_id:
                accept_msg = AgentMessage(
                    sender=self.agent_id,
                    receiver=bid.agent_id,
                    performative=Performative.ACCEPT_PROPOSAL,
                    content={"task": task.__dict__, "strategy": bid.strategy},
                    conversation_id=task.task_id
                )
                self._log_message(accept_msg)
                print(f"  ✅ ADJUDICADO a {winner.agent_id}")
            else:
                reject_msg = AgentMessage(
                    sender=self.agent_id,
                    receiver=bid.agent_id,
                    performative=Performative.REJECT_PROPOSAL,
                    content={"reason": "Better bid received"},
                    conversation_id=task.task_id
                )
                self._log_message(reject_msg)
        
        return winner.agent_id
    
    def _select_winner(self, bids: List[Bid], task: RepairTask) -> Bid:
        """
        TODO: Implementa la lógica de selección.
        
        Reglas:
        1. Descarta bids con estimated_time_ms > task.deadline_ms
        2. Entre los restantes, elige el de mayor confidence
        3. En caso de empate, elige el de menor tiempo estimado
        """
        # Placeholder — implementa la lógica real
        eligible = [b for b in bids if b.estimated_time_ms <= task.deadline_ms]
        if not eligible:
            eligible = bids  # Si nadie cumple deadline, elige el menos malo
        return max(eligible, key=lambda b: (b.confidence, -b.estimated_time_ms))
    
    def _log_message(self, message: AgentMessage):
        self.message_log.append(message)


class WorkerAgent:
    """
    Agente worker que puede ejecutar tareas de reparación.
    """
    
    def __init__(self, agent_id: str, specialization: str, base_speed_ms: float):
        self.agent_id = agent_id
        self.specialization = specialization  # qué tipos de errores maneja bien
        self.base_speed_ms = base_speed_ms
        self.current_load = 0.0  # 0-1: qué tan ocupado está
    
    def evaluate_task(self, task: RepairTask, requester_id: str) -> Optional[Bid]:
        """
        Evalúa si puede hacer la tarea y genera un bid.
        Retorna None si no puede o no quiere (p.ej. demasiada carga).
        """
        # TODO: implementa la lógica de evaluación
        
        # No bid si está muy cargado
        if self.current_load > 0.8:
            return None
        
        # Calcula confianza basada en especialización
        if task.error_type == self.specialization:
            confidence = random.uniform(0.85, 0.99)  # Especialista
        else:
            confidence = random.uniform(0.50, 0.75)  # Generalista
        
        # Calcula tiempo estimado basado en carga y tamaño
        estimated_time = self.base_speed_ms * task.affected_records * (1 + self.current_load)
        
        return Bid(
            agent_id=self.agent_id,
            task_id=task.task_id,
            estimated_time_ms=estimated_time,
            confidence=confidence,
            strategy=f"{self.specialization}_repair" if task.error_type == self.specialization else "generic_repair"
        )
    
    def execute_task(self, task: RepairTask) -> dict:
        """
        TODO: Simula la ejecución de la tarea de reparación.
        En el sistema real, aquí iría la lógica de imputación, deduplicación, etc.
        """
        print(f"  🔧 [{self.agent_id}] Ejecutando reparación de {task.error_type}...")
        
        # Simula trabajo
        import time
        time.sleep(0.1)
        
        success = random.random() > 0.1  # 90% de éxito
        
        return {
            "agent_id": self.agent_id,
            "task_id": task.task_id,
            "success": success,
            "records_repaired": task.affected_records if success else 0,
            "error": None if success else "Backup not available"
        }


# ─────────────────────────────────────────────
# DEMO / TEST
# ─────────────────────────────────────────────

if __name__ == "__main__":
    print("=" * 60)
    print("CONTRACT NET PROTOCOL — Demo")
    print("=" * 60)
    
    # Crea el Manager
    manager = ManagerAgent("orchestrator-1")
    
    # Crea Workers con diferentes especializaciones
    workers = [
        WorkerAgent("repair-missing-1", "missing_values", base_speed_ms=0.5),
        WorkerAgent("repair-corruption-1", "corruption", base_speed_ms=0.8),
        WorkerAgent("repair-generic-1", "duplicates", base_speed_ms=1.2),
        WorkerAgent("repair-generic-2", "duplicates", base_speed_ms=0.9),
    ]
    
    for w in workers:
        manager.register_worker(w)
    
    # Simula tareas de reparación que llegan
    tasks = [
        RepairTask("task-001", "missing_values", affected_records=150, 
                   priority="HIGH", deadline_ms=500),
        RepairTask("task-002", "corruption", affected_records=30,
                   priority="CRITICAL", deadline_ms=200),
        RepairTask("task-003", "duplicates", affected_records=500,
                   priority="LOW", deadline_ms=2000),
    ]
    
    print("\n--- Procesando tareas ---")
    for task in tasks:
        winner_id = manager.announce_task(task)
        if winner_id:
            winner = next(w for w in workers if w.agent_id == winner_id)
            result = winner.execute_task(task)
            print(f"  📊 Resultado: {'✅ Éxito' if result['success'] else '❌ Falló'}")
    
    print(f"\n--- Log de mensajes ({len(manager.message_log)} mensajes) ---")
    for msg in manager.message_log[:5]:  # Muestra los primeros 5
        print(f"  [{msg.performative.value}] {msg.sender} → {msg.receiver}: {msg.content.get('type', '')}")
```

---

### Ejercicio 3 — Integración: DataSentinel como Agente
**Tipo:** Código | **Tiempo:** 60–90 min  
**Archivo:** `exercises/E03_sentinel_integration.py`

**Tarea:** Convierte el `DataSentinel` del Proyecto P1 en un agente que habla con el `ManagerAgent`.

Implementa la clase `SentinelAgent` que:
1. Hereda o compone el `DataSentinel` (tu trabajo del P1)
2. Convierte los resultados del análisis en mensajes FIPA-like
3. Los envía al `ManagerAgent` cuando detecta anomalías
4. El `ManagerAgent` genera `RepairTask`s basadas en el reporte

```python
class SentinelAgent:
    def __init__(self, sentinel: DataSentinel, manager: ManagerAgent):
        self.sentinel = sentinel
        self.manager = manager
        self.agent_id = "sentinel-1"
    
    def monitor_batch(self, data: pd.DataFrame) -> None:
        """
        Analiza un batch y notifica al manager si hay anomalías.
        """
        # 1. Analiza con DataSentinel
        result = self.sentinel.analyze(data)
        
        # 2. Si hay anomalías, genera mensaje INFORM
        if result['summary']['anomalies_detected'] > 0:
            # TODO: Crea el mensaje AgentMessage apropiado
            # TODO: Determina la prioridad basada en anomaly_rate y confidence
            # TODO: Envía la tarea al manager via manager.announce_task()
            pass
```

---

### Ejercicio 4 — Análisis: Coordinación y Fallos
**Tipo:** Análisis escrito | **Tiempo:** 30 min  
**Archivo:** `exercises/E04_coordination_analysis.md`

Lee MAS Ch. 9.6 (Coordination) y responde:

1. De las 4 estrategias de coordinación (partial global planning, joint intentions, mutual modelling, norms), ¿cuál usarías en tu sistema GUARDIAN? Justifica con un escenario concreto de error en datos.

2. ¿Qué pasa con el sistema si el `OrchestratorAgent` falla? Diseña un mecanismo de "leader election" simple (en pseudocódigo) para que un worker tome el rol de manager temporalmente.

3. Identifica una situación donde los agentes podrían entrar en deadlock. ¿Cómo lo prevendrías?

---

## ✅ Checklist de Completitud

- [ ] Leí MAS Ch. 6–9 (especialmente 8 y 9)
- [ ] Leí AIMA Ch. 17.1–17.2
- [ ] Completé E01 (diseño del sistema en papel)
- [ ] Completé E02 (Contract Net Protocol funciona)
- [ ] Completé E03 (DataSentinel integrado como agente)
- [ ] Completé E04 (análisis de coordinación)
- [ ] Puedo explicar el Contract Net Protocol sin mirar el código

> **Siguiente módulo → M05 Deep Learning for Threat Detection**  
> Tu sistema multi-agente ya coordina agentes clásicos. Ahora agregarás un agente especializado en detección de amenazas complejas usando redes neuronales.
