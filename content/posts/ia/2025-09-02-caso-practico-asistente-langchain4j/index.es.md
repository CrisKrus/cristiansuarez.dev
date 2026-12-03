---
title: "Caso práctico con LangChain4j: asistente vertical con cálculos y preferencias"
slug: "ia/caso-practico-asistente-vertical-langchain4j"
date: 2025-09-02T00:00:00.000Z
draft: false
hideLastModified: false
summary: "Cómo diseñar un asistente vertical con LangChain4j que combina herramientas, memoria estructurada y lógica determinista para ofrecer recomendaciones personalizadas."
categories: [ia]
tags: [ejemplo-práctico, tutorial, agentes, asistente, langchain, llm, inteligencia-artificial]
---

## Caso práctico con LangChain4j: asistente vertical con cálculos y preferencias

Construir un asistente vertical centrado en un dominio concreto permite maximizar el valor de LangChain4j sin caer en la complejidad de un agente generalista. Este ejemplo propone un sistema de **formación continua personal** que ofrece recomendaciones de estudio basadas en objetivos y disponibilidad del usuario.

### 1. Requisitos y alcance

El asistente:

* Recoge preferencias y disponibilidad del usuario.
* Calcula planes de estudio semanales.
* Ajusta sus recomendaciones según el progreso y feedback.

No se encarga de:

* Contenido académico ni validación de conocimientos.
* Coordinación entre múltiples usuarios o calendarios externos.

### 2. Diseño de tools

Las herramientas se centran en tres áreas:

* `getUserProfile`: Recupera objetivos y disponibilidad.
* `calcStudyPlan(hours_per_week)`: Genera un plan semanal.
* `decisionAlgo(preferences, goal)`: Evalúa si la recomendación es adecuada.

Cada tool tiene contratos de entrada/salida claros y validaciones aplicadas por el backend.

### 3. Memoria y estado

El sistema guarda información clave estructurada:

* **Preferencias**: frecuencia, estilo de aprendizaje.
* **Objetivo**: tema, nivel deseado, horizonte temporal.
* **Histórico**: planes propuestos y aceptados.

Este estado es consultado por el agente o las tools según el flujo de conversación.

### 4. Router y políticas de ruteo

Se utiliza un router determinista que decide entre:

* Calcular un plan directamente (`calcStudyPlan`) si los inputs están claros.
* Delegar al agente (`Agentic`) si hay ambigüedad o necesidad de interpretación.

![Diagrama del router determinista](/images/posts/ia/caso-practico-langchain4j/img.png)

[//]: # (```mermaid)

[//]: # (flowchart TB)

[//]: # (User --> Chat --> API --> Router)

[//]: # (Router -->|determinista| calcStudyPlan)

[//]: # (Router -->|ambigua| Agentic)

[//]: # (Agentic --> getUserProfile & decisionAlgo)

[//]: # (decisionAlgo --> State[&#40;Estado/Preferencias&#41;])

[//]: # (```)

### 5. Métricas de éxito y pruebas

Para evaluar el sistema se monitorizan:

* **Tasa de plan aceptado**: % de recomendaciones que el usuario confirma.
* **Tiempo a primera recomendación**: desde el inicio hasta un plan viable.
* **Satisfacción percibida**: opcional, vía encuesta.

Pruebas A/B y muestreo controlado permiten ajustar herramientas y lógica de decisión.

### Tabla de diseño de tools

| Tool             | Parámetros            | Salida                    | Ejemplo                              | Validaciones                   |
| ---------------- | --------------------- | ------------------------- | ------------------------------------ | ------------------------------ |
| `getUserProfile` | `userId`              | JSON con preferencias     | `{"goal":"certificación A","hrs":5}` | ID válido                      |
| `calcStudyPlan`  | `hours_per_week`      | Plan semanal estructurado | `[{"day":"Mon","duration":1.5}]`     | Rango horas, estructura        |
| `decisionAlgo`   | `preferences`, `goal` | Bool + motivo             | `{valid:true,reason:"OK_MATCH"}`     | Presencia de claves requeridas |

### Checklist operativo

* Datos mínimos antes de recomendar.
* Límite de tokens y pasos por sesión.
* Trazabilidad de cada plan generado.
* Pruebas A/B de distintas configuraciones.

### Preguntas frecuentes

* **¿Cómo se actualizan las preferencias del usuario?**

  * Mediante acciones explícitas (comando o botón), con validación estructurada.

* **¿Qué ocurre si hay conflicto entre objetivo y disponibilidad?**

  * El sistema lo detecta en `decisionAlgo` y ofrece alternativas realistas.

### Conclusión

Este caso práctico muestra cómo implementar un asistente vertical usando LangChain4j de forma modular, controlada y auditable. El equilibrio entre lógica determinista, herramientas bien definidas y uso puntual del razonamiento del LLM permite construir experiencias útiles sin perder trazabilidad ni eficiencia.

### Referencias a artículos relacionados

* [Workflows, Agentic y Agents en LangChain4j: el mapa para no perderse][el-mapa-para-no-perderser]
* [Diseñando un “Workflow Router” determinista delante de tu agente][workflow-router]
* [Agentic en LangChain4j: toolbox bien diseñado o caos asegurado][agentic-toolbox]
* [Memoria conversacional que sí funciona: ventana, resúmenes y “pinned facts”][memoria-conversacional]
* [Estado estructurado y decisiones deterministas: no todo va en el prompt][estado-estructurado]
* [RAG en producción: retriever ≠ razonamiento (y por qué te importa)][RAG-en-produccion]
* [Observabilidad y Evals: cómo detectar a tiempo que tu asistente se desvió][observabilidad-evals]
* [Patrones de error comunes al pasar de workflow a agente (y cómo evitarlos)][patrones-de-error]
* [Arquitectura de referencia: front de chat + backend con contexto + LC4j][arquitectura-de-referencia]
* [Buenas prácticas en el diseño de APIs REST para asistentes conversacionales][buenas-practicas-api-rest]

[el-mapa-para-no-perderser]: https://leanmind.es/es/blog/workflows-agentic-y-agents-en-langchain4j
[workflow-router]: https://leanmind.es/es/blog/disenando-un-workflow-router-determinista-delante-de-tu-agente
[agentic-toolbox]: https://leanmind.es/es/blog/agentic-en-langchain4j-toolbox-bien-disenado-o-caos-asegurado
[memoria-conversacional]: https://leanmind.es/es/blog/memoria-conversacional-que-si-funciona-ventana-resumenes-y-pinned-facts
[estado-estructurado]: https://leanmind.es/es/blog/estado-estructurado-y-decisiones-deterministas-no-todo-va-en-el-prompt
[RAG-en-produccion]: https://leanmind.es/es/blog/rag-en-produccion-retriever-razonamiento-y-por-que-te-importa
[observabilidad-evals]: https://leanmind.es/es/blog/7-observabilidad-y-evals-como-detectar-a-tiempo-que-tu-asistente-se-desvio
[patrones-de-error]: https://leanmind.es/es/blog/patrones-error-comunes-workflow-agente
[arquitectura-de-referencia]: https://leanmind.es/es/blog/arquitectura-de-referencia-front-de-chat-backend-con-contexto-lc4j
[buenas-practicas-api-rest]: https://leanmind.es/es/blog/buenas-practicas-en-el-diseno-de-apis-rest-para-asistentes-conversacionales