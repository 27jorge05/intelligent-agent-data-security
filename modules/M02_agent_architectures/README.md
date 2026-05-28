# M02 · Agent Architectures
### Módulo 2 — Arquitecturas de Agentes Inteligentes

> **Duración:** 3 semanas | **Horas:** 15–30h  
> **Libros:** MAS Ch. 2–5 · AIMA Ch. 2.4

---

## 🎯 Objetivo

Entender y comparar formalmente los tipos de arquitecturas de agentes para decidir cuál usar en un sistema de gestión de errores.

---

## 📖 Guía de Lectura

| Semana | Lectura | Foco |
|--------|---------|------|
| 1 | MAS Ch. 2 (pp. 15–42) + AIMA Ch. 2.4 (pp. 65–78) | Entornos, arquitecturas abstractas, tipos de agentes |
| 2 | MAS Ch. 3 (pp. 47–64) + MAS Ch. 4 (pp. 65–88) | Agentes deductivos, BDI, HOMER, PRS |
| 3 | MAS Ch. 5 (pp. 89–103) + Ejercicios | Reactivo, híbrido, TouringMachines, InteRRaP |

---

## 🔑 Tabla Comparativa — Arquitecturas

| Arquitectura | Memoria | Planificación | Velocidad | Uso en seguridad de datos |
|-------------|---------|--------------|-----------|--------------------------|
| Simple Reflex | ❌ No | ❌ No | ⚡ Muy alta | Alertas inmediatas, reglas fijas |
| Model-Based | ✅ Estado | ❌ No | 🔄 Media | Tracking de pipeline state |
| Goal-Based | ✅ Estado | ✅ Sí | 🐢 Lenta | Recovery planning |
| BDI | ✅ Beliefs | ✅ Intentions | 🔄 Media | Sistema completo GUARDIAN |
| Reactive | ❌ No | ❌ No | ⚡⚡ Máxima | Defensa adversarial en tiempo real |
| Hybrid | ✅ Capas | ✅ Alto nivel | ⚡🔄 Variable | Arquitectura final recomendada |

---

## 🛠️ Ejercicios

1. **[Teórico]** Completa la tabla PEAS para los 5 agentes de GUARDIAN con la arquitectura más adecuada para cada uno. Justifica.

2. **[Código]** Implementa un agente BDI en Python con las clases `BeliefBase`, `DesireSet`, `IntentionStack`. El agente monitorea un CSV y actualiza sus beliefs en cada ciclo.
   ```python
   class BDIAgent:
       def __init__(self):
           self.beliefs = {}      # Estado del mundo
           self.desires = []      # Objetivos posibles
           self.intentions = []   # Plan actual
       
       def perceive(self, environment_state: dict) -> None:
           """Actualiza beliefs basado en nueva percepción"""
           pass
       
       def deliberate(self) -> str:
           """Elige el desire más relevante dado los beliefs actuales"""
           pass
       
       def plan(self, desire: str) -> list:
           """Genera lista de acciones para lograr el desire"""
           pass
       
       def execute(self) -> None:
           """Ejecuta la primera acción del plan"""
           pass
       
       def run_cycle(self, perception: dict) -> None:
           """Un ciclo completo: perceive → deliberate → plan → execute"""
           pass
   ```

3. **[Análisis]** Lee InteRRaP (MAS 5.3.2) y dibuja su arquitectura en texto-art. ¿Por qué es un buen modelo para GUARDIAN?

---

## ✅ Checklist
- [ ] Leí MAS Ch. 2–5
- [ ] Leí AIMA Ch. 2.4
- [ ] Implementé el agente BDI (ejercicio 2)
- [ ] Puedo explicar la diferencia entre reactive y deliberative sin mirar notas
- [ ] Elegí y justifiqué la arquitectura para cada agente de GUARDIAN

> **Siguiente → M03 ML Anomaly Detection**
