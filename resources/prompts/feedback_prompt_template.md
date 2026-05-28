# 🔄 Prompt de Feedback y Práctica Iterativa
### Para generar nuevos ejercicios, recibir retroalimentación detallada y desbloquear conceptos

---

## 📋 PROMPT — Desbloqueo de Concepto

> Usa cuando un concepto del libro no tiene sentido o no logras conectarlo con el código.

```
Soy un estudiante de Python intermedio aprendiendo sobre [CONCEPTO ESPECÍFICO].
Tengo conocimiento de: pandas, numpy, clases básicas de Python, scikit-learn básico.

El libro dice: [CITA O PARÁFRASIS DEL LIBRO — máximo 3 líneas]

Lo que no entiendo: [DESCRIBE TU CONFUSIÓN ESPECÍFICA]

Necesito que me expliques:
1. El concepto en términos simples, con una analogía del mundo real (no de ML)
2. Por qué existe este concepto — qué problema resuelve
3. Un ejemplo MÍNIMO en Python (máximo 20 líneas) que muestre el concepto
4. Cómo se aplica específicamente al contexto de:
   "detectar pérdida de datos o anomalías de seguridad en un pipeline"

IMPORTANTE:
- No asumas que sé nada más allá de lo que dije
- Si hay un prerequisito conceptual que me falta, explícalo primero
- Dame UNA cosa a entender, no cinco cosas a la vez
```

---

## 📋 PROMPT — Debug de Código con Explicación

> Usa cuando tu código no funciona y quieres entender POR QUÉ, no solo la corrección.

```
Tengo un error en mi código. Necesito:
1. Que identifiques el error
2. Que expliques POR QUÉ es un error (no solo el fix)
3. La corrección con comentarios
4. Una regla general que me ayude a no cometer este error en el futuro

CONTEXTO:
- Módulo del roadmap: [M0X]
- Lo que el código debería hacer: [descripción]
- Lo que hace en cambio: [comportamiento actual]

ERROR QUE RECIBO:
```
[pega el error completo aquí]
```

CÓDIGO:
```python
[pega tu código aquí]
```

RESTRICCIÓN: no hagas el código más complejo de lo que era. Solo el fix mínimo necesario.
```

---

## 📋 PROMPT — Revisión de Diseño (antes de codear)

> Usa ANTES de escribir código para validar que tu enfoque es correcto.

```
Voy a implementar [COMPONENTE/FUNCIONALIDAD].
Antes de escribir el código, quiero validar mi diseño.

CONTEXTO DEL SISTEMA:
Estoy construyendo GUARDIAN — un sistema multi-agente de seguridad de datos.
El componente que voy a construir es [NOMBRE] y su responsabilidad es [DESCRIPCIÓN].

MI PLAN:
[describe en pseudocódigo o texto tu enfoque]

Necesito que revises:
1. ¿Hay algún problema de diseño obvio? (dependencias circulares, mezcla de responsabilidades, etc.)
2. ¿Hay un patrón de diseño más adecuado para este caso?
3. ¿Qué edge cases debería manejar que no consideré?
4. ¿Hay algún error de seguridad de datos implícito en este diseño?

NO me des el código completo. Dame dirección y deja que yo lo implemente.
```

---

## 📋 PROMPT — Generador de Casos de Prueba

> Usa cuando terminaste un ejercicio y quieres testear si realmente funciona bien.

```
Acabo de implementar: [NOMBRE DE LA FUNCIÓN/CLASE]

Descripción: [qué hace]

Código:
```python
[tu implementación]
```

Genera para mí:
1. 5 casos de prueba en pytest — incluyendo:
   - 2 casos "happy path" (funciona como se espera)
   - 2 casos edge case (inputs raros pero válidos)
   - 1 caso de error (input que debería fallar con gracia)

2. Para cada test: describe en una línea QUÉ está probando y POR QUÉ ese caso importa
   para un sistema de seguridad de datos

3. Si tu análisis revela que falta manejar algún caso, dímelo antes de los tests

Formato: código pytest ejecutable directamente.
```

---

## 📋 PROMPT — Conectar Teoría con Práctica

> Usa cuando terminaste de leer un capítulo y quieres consolidar el conocimiento.

```
Acabo de terminar de leer: [LIBRO] Capítulo [X]: [TÍTULO]

Los conceptos principales que aprendí son:
- [concepto 1]
- [concepto 2]  
- [concepto 3]

Crea para mí UN ejercicio de código que:
1. Requiera usar directamente al menos 2 de estos conceptos
2. Sea relevante para el sistema GUARDIAN (agente de seguridad de datos)
3. Tenga un enunciado claro con input/output esperado
4. Incluya datos de prueba listos para usar (no tengo que buscarlos)
5. Pueda completarse en 30–60 minutos

Después de darme el ejercicio, incluye:
- Las 3 preguntas que me harías en una entrevista técnica sobre estos conceptos
- Un hint que puedo leer si me bloqueo a los 20 minutos (que no revele la solución)
```

---

## 📋 PROMPT — Revisión de Progreso Semanal

> Usa al final de cada semana para hacer retrospectiva y ajustar el plan.

```
Estoy siguiendo un roadmap de aprendizaje sobre sistemas multi-agente y seguridad de datos en ML.

Esta semana:
- Módulo en el que estoy: [M0X]
- Lo que completé: [lista de lo que hiciste]
- Lo que NO completé: [lista + razón breve]
- Donde me trabé más: [concepto o ejercicio específico]
- Tiempo invertido: [horas reales]

Dame:
1. Una evaluación honesta de mi ritmo (¿voy bien para 6 meses?)
2. Si me atrasé, sugiere qué recortar sin comprometer el objetivo final (GUARDIAN)
3. Para el concepto donde me trabé, dame un recurso alternativo (video, artículo, ejemplo)
4. El plan específico para la próxima semana: qué leer y en qué orden
5. Una pregunta de reflexión sobre lo que aprendí esta semana

Sé directo. No me digas que voy bien si no voy bien.
```

---

## 📋 PROMPT — Preparación para Entrevista Técnica

> Usa después de completar cada proyecto (P1, P2, P3) para practicar cómo explicarlo.

```
Acabo de completar el proyecto: [P1 / P2 / P3 — NOMBRE]

Descripción breve de lo que construí:
[2-3 oraciones]

Tecnologías usadas: [lista]

Simula ser un entrevistador técnico que evalúa este proyecto para un rol de 
"ML Engineer - Data Reliability" en una empresa de fintech.

Hazme 5 preguntas técnicas que un entrevistador real haría:
- 2 sobre las decisiones de diseño que tomé
- 1 sobre las limitaciones o trade-offs del sistema
- 1 sobre cómo escalarlo a producción
- 1 sobre seguridad o robustez

Después de que yo responda (en un mensaje siguiente), evalúa mis respuestas y:
- Señala qué respondí bien
- Corrige lo que respondí mal o impreciso
- Dame la respuesta modelo para las que fallé
```

---

## 💡 Guía de Uso / Usage Guide

### Cómo integrar estos prompts en tu flujo de trabajo:

```
📖 Leer capítulo
     ↓
[Prompt: Conectar Teoría con Práctica]
     ↓
🛠️ Hacer ejercicio
     ↓
[Prompt: Debug si hay errores]
     ↓
✅ Ejercicio completo
     ↓
[Prompt: Generador de Casos de Prueba]
     ↓
📝 Antes de proyecto grande
     ↓
[Prompt: Revisión de Diseño]
     ↓
🏗️ Construir proyecto
     ↓
[Prompt de eval_prompt_template.md: Feedback de Proyecto]
     ↓
📅 Fin de semana
     ↓
[Prompt: Revisión de Progreso Semanal]
```

### Regla de oro:
> **Nunca uses estos prompts para que la IA haga el trabajo por ti.**  
> Úsalos para que la IA te enseñe a hacerlo mejor tú mismo.  
> La diferencia entre un practicante y un profesional es exactamente esa.
