# Paso 5.1 — Introducción a la Gestión de Riesgos

## 1. Introducción

### 1.1 Propósito del documento

Este documento describe cómo el equipo aborda la **gestión de riesgos** de ProCertify bajo criterios normativos. Se adapta (*tailoring*) el proceso **6.3.4 Gestión de riesgos** de la ISO/IEC/IEEE 12207:2017, complementado con el objetivo genérico **GG 2** y el área de proceso **Gestión del Riesgo (RSKM)** de CMMI. El ejercicio lo lidera `@saandrader19`; los demás integrantes participan en la identificación y son responsables de los riesgos que se les asignan.

ProCertify es un proyecto con riesgos propios marcados: depende de servicios externos (IA, agente antifraude, 2FA, correo y pasarela de pagos), trata imágenes y registros biométricos confidenciales, debe soportar picos de carga en las fechas de examen y tiene dos hitos fijos (beta en el mes 3 y versión final en el mes 6, según `04c-Modelo-Ciclo-Vida`).

### 1.2 Documentos complementarios

| Página / artefacto | Qué contiene | Relación con este documento |
|---|---|---|
| [[03a-Mapa-Procesos-Caracterizacion]] | Mapa de procesos; 6.3.4 está seleccionado como proceso estratégico | Insumo: ubicación del proceso en el proyecto |
| [[04b-Declaracion-Alcance]] | Objetivos, restricciones y alcance | Insumo: contexto de la gestión de riesgos |
| [[04c-Modelo-Ciclo-Vida]] | Ciclo de vida incremental (beta y versión final) | Insumo: momentos de revisión de los riesgos |
| Issues `[RSG-XX]` y vista *Registro de Riesgos* del Project | Registro de riesgos (perfil de riesgo) | Resultado de este proceso |

---

## 2. Uso y adaptación de las normas (*tailoring*)

### 2.1 ISO/IEC/IEEE 12207:2017 — Proceso 6.3.4 Gestión de riesgos

**Propósito del proceso (6.3.4.1):** «El propósito del proceso de Gestión de riesgos es identificar, analizar, tratar y monitorear los riesgos de forma continua». La norma aclara que un riesgo positivo se conoce como **oportunidad** y que puede abordarse dentro de este mismo proceso.

**Contexto que justifica la adaptación.** En este paso el proyecto se **planifica**, no se ejecuta. Por eso se aplican completas las actividades que preparan la gestión de riesgos y producen el registro (planificar, gestionar el perfil y analizar). Del tratamiento se aplica todo lo que define *qué* se hará, pero no la implementación de las acciones. Del monitoreo se define el plan, que se ejecutará durante los dos incrementos.

| Actividad y tarea de 6.3.4.3 | Decisión | Justificación |
|---|---|---|
| **a) Planificar la gestión de riesgos** — tarea 1: Definir la estrategia de gestión de riesgos | **Se aplica** | Fija cómo se identifican, analizan, tratan y monitorean los riesgos de ProCertify antes de registrarlos. La nota de la tarea incluye los riesgos de los proveedores: los de los cinco servicios externos que se adquieren (6.1.1) se suben al registro del proyecto |
| a) tarea 2: Definir y registrar el contexto del proceso de Gestión de riesgos | **Se aplica** | Define las categorías de riesgo del proyecto (técnicos y de servicios externos, seguridad y privacidad, rendimiento y disponibilidad, alcance y requisitos, gestión del proyecto) a partir de los objetivos, supuestos y restricciones de `04b`. Siguiendo la nota 2 de la tarea, el contexto incluye también las **oportunidades** |
| **b) Gestionar el perfil de riesgo** — tarea 1: Definir y registrar los umbrales de riesgo y las condiciones bajo las cuales se puede aceptar un nivel de riesgo | **Se aplica** | Sin umbrales comunes, un impacto «alto» para un integrante puede ser «medio» para otro. Se adoptan los umbrales de la sección 2.4, sobre la escala del formulario *Riesgo* |
| b) tarea 2: Establecer y mantener un perfil de riesgo | **Se aplica** | El perfil de riesgo son los issues `[RSG-XX]`: cada uno registra probabilidad, impacto, nivel, estrategia, plan de acción y responsable (Assignee). La vista *Registro de Riesgos* del Project los reúne |
| b) tarea 3: Proporcionar periódicamente el perfil de riesgo pertinente a los interesados, según sus necesidades | **Se aplica parcialmente** | El perfil queda disponible de forma permanente en la vista *Registro de Riesgos*, y se presenta al cliente (el docente, en el escenario de la licitación) en cada hito: beta y versión final. No se definen informes periódicos adicionales |
| **c) Analizar los riesgos** — tarea 1: Identificar los riesgos en las categorías descritas en el contexto de la gestión de riesgos | **Se aplica** | Se identifican en una lluvia de riesgos con los cuatro integrantes, recorriendo cada categoría del contexto |
| c) tarea 2: Estimar la probabilidad de ocurrencia y las consecuencias de cada riesgo identificado | **Se aplica** | Análisis cualitativo con la escala Baja / Media / Alta del formulario *Riesgo* (sección 2.4). La nota de la tarea orienta las consecuencias hacia impactos técnicos, de cronograma, de costo o de calidad |
| c) tarea 3: Evaluar cada riesgo frente a sus umbrales de riesgo | **Se aplica** | El nivel (probabilidad × impacto) ubica cada riesgo como bajo, medio o alto, y de eso dependen su prioridad y su frecuencia de revisión |
| c) tarea 4: Para cada riesgo que no cumpla su umbral, definir y registrar las estrategias y medidas de tratamiento recomendadas | **Se aplica** | Todo riesgo medio o alto lleva una estrategia (evitar, transferir, mitigar o aceptar) y un plan de acción en su issue. Para las oportunidades, el plan de acción indica si se busca explotarlas, mejorarlas o compartirlas |
| **d) Tratar los riesgos** — tarea 1: Identificar las alternativas recomendadas para el tratamiento de los riesgos | **Se aplica** | Es el plan de acción de cada issue `[RSG-XX]` |
| d) tarea 2: Implementar las alternativas de tratamiento para las que los interesados determinen que se deben tomar acciones para que un riesgo sea aceptable | **No se aplica** | Implementar el tratamiento es parte de la ejecución del proyecto, que no ocurre en esta entrega. Queda planificado en cada issue |
| d) tarea 3: Cuando los interesados acepten un riesgo que no cumple su umbral, considerarlo de alta prioridad y monitorearlo continuamente para determinar si se necesitan acciones de tratamiento futuras o si su prioridad ha cambiado | **Se aplica** | Un riesgo medio o alto con estrategia «Aceptar» se revisa con la frecuencia de un riesgo alto (sección 2.4) |
| d) tarea 4: Una vez seleccionado un tratamiento, coordinar la acción de la dirección | **Se aplica** | Como indica la nota de la tarea, se coordina mediante el proceso 6.3.2 Evaluación y control del proyecto, seleccionado en `03a` |
| **e) Monitorear los riesgos** — tarea 1: Monitorear continuamente los riesgos y el contexto de la gestión de riesgos para detectar cambios, y evaluar los riesgos cuando su estado haya cambiado | **Se aplica parcialmente** | Se define el plan de monitoreo (frecuencias de la sección 2.4 y revisión completa al inicio de cada incremento), que se ejecuta durante el proyecto |
| e) tarea 2: Implementar y monitorear medidas para evaluar la efectividad de los tratamientos de los riesgos | **Se aplica parcialmente** | Se define la medida: el nivel del riesgo antes y después del tratamiento. Su seguimiento ocurre durante la ejecución |
| e) tarea 3: Monitorear continuamente la aparición de nuevos riesgos y fuentes a lo largo del ciclo de vida | **Se aplica parcialmente** | Cada revisión incluye la pregunta de si apareció un riesgo nuevo; si es así, se crea su issue `[RSG-XX]`. Se ejecuta durante el proyecto |

### 2.2 CMMI — Objetivo y prácticas genéricas

Se persigue el objetivo genérico **GG 2 Institucionalizar un proceso administrado**, con las siguientes prácticas:

| Práctica genérica | Qué exige | Cómo se cumple en el proyecto |
|---|---|---|
| **GP 2.2 Planificar el proceso** | Definir cómo se ejecutará el proceso | Este documento: tareas seleccionadas de 6.3.4, escalas, umbrales y frecuencias de revisión |
| **GP 2.3 Proveer Recursos** | Disponer de los recursos para ejecutarlo | Formulario de issue *Riesgo*, vista *Registro de Riesgos* del Project y el tiempo de la reunión de identificación de riesgos |
| **GP 2.4 Asignar responsabilidades** | Designar responsables | `@saandrader19` lidera el proceso; cada riesgo tiene un responsable, que es el Assignee de su issue |
| **GP 2.6 Administrar la configuración** | Controlar versiones y líneas base | El historial de los issues conserva cada cambio; todo cambio de probabilidad, impacto o estrategia se justifica con un comentario en el issue |
| **GP 2.7 Identificar e involucrar a los interesados** | Determinar quiénes intervienen y cómo | Los cuatro integrantes identifican los riesgos; el cliente (el docente) recibe el perfil en cada hito |
| **GP 2.8 Monitorear y controlar los procesos** | Seguir el proceso frente a su plan y corregir desviaciones | Revisiones con la frecuencia de la sección 2.4 y revisión completa al inicio de cada incremento |

*Prácticas genéricas no seleccionadas:* GP 2.1 (no hay políticas organizacionales: es un proyecto único), GP 2.5 (el equipo recibió la formación en la clase de gestión de riesgos), GP 2.9 (no hay un auditor independiente del equipo) y GP 2.10 (la presentación del perfil al cliente ya la cubre la tarea b)3) de la ISO).

### 2.3 CMMI — Área de proceso Gestión del Riesgo (RSKM)

| Objetivo / práctica | Aplicación |
|---|---|
| **SG 1 Preparar la Gestión del Riesgo** — «Se establece y mantiene una estrategia para identificar, analizar y mitigar riesgos.» | Aplica |
| SP 1.1 Determinar Fuentes y Categorías de Riesgo | Aplica: son las categorías del contexto (tarea a)2) de la ISO) |
| SP 1.2 Definir Parámetros de Riesgo | Aplica: escalas, umbrales y frecuencias de la sección 2.4 (tarea b)1) de la ISO) |
| SP 1.3 Establecer una Estrategia para la Gestión del Riesgo | Aplica: es la estrategia de la tarea a)1) de la ISO, descrita en este documento |
| **SG 2 Identificar y Analizar Riesgos** — «Los riesgos son identificados y analizados para determinar su importancia relativa.» | Aplica |
| SP 2.1 Identificar Riesgos | Aplica: lluvia de riesgos por categoría (tarea c)1) de la ISO) |
| SP 2.2 Evaluar, Categorizar y Priorizar Riesgos | Aplica: nivel = probabilidad × impacto y prioridad según el umbral (tareas c)2) y c)3) de la ISO) |
| **SG 3 Mitigar Riesgos** — «Los riesgos son manejados y mitigados para reducir su impacto negativo en los objetivos.» | Aplica parcialmente |
| SP 3.1 Desarrollar Planes de Mitigación de Riesgo | Aplica: plan de acción de cada issue `[RSG-XX]` (tareas c)4) y d)1) de la ISO) |
| SP 3.2 Implementar Planes de Mitigación de Riesgo | No se aplica: es ejecución del proyecto, por la misma razón que la tarea d)2) de la ISO |

### 2.4 Parámetros de riesgo adoptados

Se usa la escala de tres niveles del formulario *Riesgo* del repositorio, obligatorio según la rúbrica, y se calcula el nivel como probabilidad × impacto, como en el método visto en clase:

| Parámetro | Definición |
|---|---|
| Probabilidad | Baja = 1, Media = 2, Alta = 3 |
| Impacto | Bajo = 1, Medio = 2, Alto = 3, considerando cronograma, costo, calidad y aspectos técnicos |
| Nivel | Probabilidad × impacto (de 1 a 9) |
| Bajo (1 a 2) | Se puede aceptar; se vigila en la revisión de cada incremento |
| Medio (3 a 4) | Requiere estrategia y plan de acción; se revisa cada 15 días |
| Alto (6 a 9) | Requiere estrategia y plan de acción; se revisa cada semana |

En las oportunidades, el nivel se calcula igual, pero mide el beneficio esperado en lugar del daño.

---

## 3. Narrativa de implementación: cómo se lleva a cabo el proceso

_(se completa con el registro de riesgos `[RSG-XX]`)_

---

> El Registro de Riesgos completo (causa, efecto, responsable, análisis
> cualitativo, estrategia, plan de acción) se lleva como **Issues** con
> label `riesgo` — ver vista "Registro de Riesgos" en el Project.
