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

> Fuente: ISO/IEC/IEEE 12207:2017(E), *Systems and software engineering — Software life cycle processes*, texto oficial en inglés; las traducciones al español son del equipo. (6.3.4, pp. 44–46).

**Propósito del proceso (`6.3.4.1`)** «The purpose of the Risk Management process is to identify, analyze, treat and monitor the risks continually.» *(Trad.: «El propósito del proceso de Gestión de Riesgos es identificar, analizar, tratar y monitorear los riesgos de forma continua.»)* La cláusula añade «The Risk Management process is a continual process for systematically addressing risk throughout the life cycle of a system product or service. It can be applied to risks related to the acquisition, development, maintenance or operation of a system.» *(Trad.: «El proceso de Gestión de Riesgos es un proceso continuo para abordar sistemáticamente el riesgo a lo largo del ciclo de vida de un producto o servicio de sistema. Puede aplicarse a los riesgos relacionados con la adquisición, el desarrollo, el mantenimiento o la operación de un sistema.»)*

**Nota informativa de `6.3.4.1`** «Risk is defined in ISO Guide 73:2009 as “The effect of uncertainty on objectives”. This has an attached Note 1, “An effect is a deviation from the expected — positive and/or negative”. A positive risk is commonly known as an opportunity, and can be addressed within the Risk Management process.» *(Trad.: «La Guía ISO 73:2009 define el riesgo como “el efecto de la incertidumbre sobre los objetivos”. A esta definición se adjunta la Nota 1, “Un efecto es una desviación de lo esperado, positiva o negativa, o ambas”. Un riesgo positivo se conoce comúnmente como oportunidad y puede abordarse dentro del proceso de Gestión de Riesgos.»)*

**Contexto que justifica la adaptación.** En este paso el proyecto se **planifica**, no se ejecuta. Por eso se aplican completas las actividades que preparan la gestión de riesgos y producen el registro (planificar, gestionar el perfil y analizar). Del tratamiento se aplica todo lo que define *qué* se hará, pero no la implementación de las acciones. Del monitoreo se define el plan, que se ejecutará durante los dos incrementos.

**Enunciado introductorio (`6.3.4.3`)** «The project shall implement the following activities and tasks in accordance with applicable organization policies and procedures with respect to the Risk Management process.» *(Trad.: «El proyecto deberá implementar las siguientes actividades y tareas de conformidad con las políticas y los procedimientos de la organización que sean aplicables al proceso de Gestión de Riesgos.»)*

| Actividad y tarea de 6.3.4.3 (cita textual) | Decisión | Justificación |
|---|---|---|
| **6.3.4.3 a)** «Plan risk management.» *(Trad.: «Planificar la gestión de riesgos.»)*<br>**6.3.4.3 a) 1)** «Define the risk management strategy.» *(Trad.: «Definir la estrategia de gestión de riesgos.»)* | **Se aplica** | Fija cómo se identifican, analizan, tratan y monitorean los riesgos de ProCertify antes de registrarlos. La nota de la tarea incluye los riesgos de los proveedores: los de los cinco servicios externos que se adquieren (6.1.1) se suben al registro del proyecto |
| **6.3.4.3 a) 2)** «Define and record the context of the Risk Management process.» *(Trad.: «Definir y registrar el contexto del proceso de Gestión de Riesgos.»)* | **Se aplica** | Define las categorías de riesgo del proyecto (técnicos y de servicios externos, seguridad y privacidad, rendimiento y disponibilidad, alcance y requisitos, gestión del proyecto) a partir de los objetivos, supuestos y restricciones de `04b`. Siguiendo la nota 2 de la tarea, el contexto incluye también las **oportunidades** |
| **6.3.4.3 b)** «Manage the risk profile.» *(Trad.: «Gestionar el perfil de riesgo.»)*<br>**6.3.4.3 b) 1)** «Define and record the risk thresholds and conditions under which a level of risk may be accepted.» *(Trad.: «Definir y registrar los umbrales de riesgo y las condiciones bajo las cuales se puede aceptar un nivel de riesgo.»)* | **Se aplica** | Sin umbrales comunes, un impacto «alto» para un integrante puede ser «medio» para otro. Se adoptan los umbrales de la sección 2.4, sobre la escala del formulario *Riesgo* |
| **6.3.4.3 b) 2)** «Establish and maintain a risk profile.» *(Trad.: «Establecer y mantener un perfil de riesgo.»)* | **Se aplica** | El perfil de riesgo son los issues `[RSG-XX]`: cada uno registra probabilidad, impacto, nivel, estrategia, plan de acción y responsable (Assignee). La vista *Registro de Riesgos* del Project los reúne |
| **6.3.4.3 b) 3)** «Periodically provide the relevant risk profile to stakeholders based upon their needs.» *(Trad.: «Proporcionar periódicamente el perfil de riesgo pertinente a las partes interesadas según sus necesidades.»)* | **Se aplica parcialmente** | El perfil queda disponible de forma permanente en la vista *Registro de Riesgos*, y se presenta al cliente (el docente, en el escenario de la licitación) en cada hito: beta y versión final. No se definen informes periódicos adicionales |
| **6.3.4.3 c)** «Analyze risks.» *(Trad.: «Analizar los riesgos.»)*<br>**6.3.4.3 c) 1)** «Identify risks in the categories described in the risk management context.» *(Trad.: «Identificar los riesgos en las categorías descritas en el contexto de la gestión de riesgos.»)* | **Se aplica** | Se identifican en una lluvia de riesgos con los cuatro integrantes, recorriendo cada categoría del contexto |
| **6.3.4.3 c) 2)** «Estimate the likelihood of occurrence and consequences of each identified risk.» *(Trad.: «Estimar la probabilidad de ocurrencia y las consecuencias de cada riesgo identificado.»)* | **Se aplica** | Análisis cualitativo con la escala Baja / Media / Alta del formulario *Riesgo* (sección 2.4). La nota de la tarea orienta las consecuencias hacia impactos técnicos, de cronograma, de costo o de calidad |
| **6.3.4.3 c) 3)** «Evaluate each risk against its risk thresholds.» *(Trad.: «Evaluar cada riesgo frente a sus umbrales de riesgo.»)* | **Se aplica** | El nivel (probabilidad × impacto) ubica cada riesgo como bajo, medio o alto, y de eso dependen su prioridad y su frecuencia de revisión |
| **6.3.4.3 c) 4)** «For each risk that does not meet its risk threshold, define and record recommended treatment strategies and measures.» *(Trad.: «Para cada riesgo que no cumpla su umbral de riesgo, definir y registrar las estrategias y medidas de tratamiento recomendadas.»)* | **Se aplica** | Todo riesgo medio o alto lleva una estrategia (evitar, transferir, mitigar o aceptar) y un plan de acción en su issue. Para las oportunidades, el plan de acción indica si se busca explotarlas, mejorarlas o compartirlas |
| **6.3.4.3 d)** «Treat risks.» *(Trad.: «Tratar los riesgos.»)*<br>**6.3.4.3 d) 1)** «Identify recommended alternatives for risk treatment.» *(Trad.: «Identificar las alternativas recomendadas para el tratamiento de los riesgos.»)* | **Se aplica** | Es el plan de acción de cada issue `[RSG-XX]` |
| **6.3.4.3 d) 2)** «Implement risk treatment alternatives for which the stakeholders determine that actions should be taken to make a risk acceptable.» *(Trad.: «Implementar las alternativas de tratamiento de riesgos para las cuales las partes interesadas determinen que se deben tomar acciones para que un riesgo sea aceptable.»)* | **No se aplica** | Implementar el tratamiento es parte de la ejecución del proyecto, que no ocurre en esta entrega. Queda planificado en cada issue |
| **6.3.4.3 d) 3)** «When the stakeholders accept a risk that does not meet its threshold, consider it a high priority and monitor it continually to determine if future risk treatment actions are necessary or if its priority has changed.» *(Trad.: «Cuando las partes interesadas acepten un riesgo que no cumple su umbral, considerarlo de alta prioridad y monitorearlo continuamente para determinar si son necesarias futuras acciones de tratamiento del riesgo o si su prioridad ha cambiado.»)* | **Se aplica** | Un riesgo medio o alto con estrategia «Aceptar» se revisa con la frecuencia de un riesgo alto (sección 2.4) |
| **6.3.4.3 d) 4)** «Once a risk treatment is selected, coordinate management action.» *(Trad.: «Una vez seleccionado un tratamiento de riesgo, coordinar la acción de la dirección.»)* | **Se aplica** | Como indica la nota de la tarea, se coordina mediante el proceso 6.3.2 Evaluación y control del proyecto, seleccionado en `03a` |
| **6.3.4.3 e)** «Monitor risks.» *(Trad.: «Monitorear los riesgos.»)*<br>**6.3.4.3 e) 1)** «Continually monitor risks and the risk management context for changes and evaluate the risks when their state has changed.» *(Trad.: «Monitorear continuamente los riesgos y el contexto de la gestión de riesgos para detectar cambios, y evaluar los riesgos cuando su estado haya cambiado.»)* | **Se aplica parcialmente** | Se define el plan de monitoreo (frecuencias de la sección 2.4 y revisión completa al inicio de cada incremento), que se ejecuta durante el proyecto |
| **6.3.4.3 e) 2)** «Implement and monitor measures to evaluate the effectiveness of risk treatments.» *(Trad.: «Implementar y monitorear medidas para evaluar la efectividad de los tratamientos de los riesgos.»)* | **Se aplica parcialmente** | Se define la medida: el nivel del riesgo antes y después del tratamiento. Su seguimiento ocurre durante la ejecución |
| **6.3.4.3 e) 3)** «Continually monitor for the emergence of new risks and sources throughout the life cycle.» *(Trad.: «Monitorear continuamente la aparición de nuevos riesgos y fuentes a lo largo del ciclo de vida.»)* | **Se aplica parcialmente** | Cada revisión incluye la pregunta de si apareció un riesgo nuevo; si es así, se crea su issue `[RSG-XX]`. Se ejecuta durante el proyecto |


---

### 2.2 CMMI — Objetivo y prácticas genéricas

Las citas de las subsecciones 2.2 y 2.3 vienen del material del curso (*Una introducción a CMMI*, White Paper 2006, pp. 12 y 33).

Se persigue el objetivo genérico **«GG 2 Institucionalizar un proceso administrado»** (p. 12). La tabla presenta cada práctica genérica de Nivel 2 con su título en *Una introducción a CMMI* (p. 12) y su aplicación en ProCertify.

| Práctica genérica (cita textual del White Paper) | Decisión | Justificación / cómo se cumple en el proyecto |
|---|---|---|
| «GP 2.1 Establecer políticas organizacionales» (p. 12) | **No se aplica** | No hay políticas organizacionales: es un proyecto único |
| «GP 2.2 Planificar el proceso» (p. 12) | **Se aplica** | Este documento: tareas seleccionadas de 6.3.4, escalas, umbrales y frecuencias de revisión |
| «GP 2.3 Proveer Recursos» (p. 12) | **Se aplica** | Formulario de issue *Riesgo*, vista *Registro de Riesgos* del Project y el tiempo de la reunión de identificación de riesgos |
| «GP 2.4 Asignar responsabilidades» (p. 12) | **Se aplica** | `@saandrader19` lidera el proceso; cada riesgo tiene un responsable, que es el Assignee de su issue |
| «GP 2.5 Entrenar al personal» (p. 12) | **No se aplica** | El equipo recibió la formación en la clase de gestión de riesgos |
| «GP 2.6 Administrar la configuración» (p. 12) | **Se aplica** | El historial de los issues conserva cada cambio; todo cambio de probabilidad, impacto o estrategia se justifica con un comentario en el issue |
| «GP 2.7 Identificar e involucrar a los interesados» (p. 12) | **Se aplica** | Los cuatro integrantes identifican los riesgos; el cliente (el docente) recibe el perfil en cada hito |
| «GP 2.8 Monitorear y controlar los procesos» (p. 12) | **Se aplica** | Revisiones con la frecuencia de la sección 2.4 y revisión completa al inicio de cada incremento |
| «GP 2.9 Evaluar adhesión objetivamente» (p. 12) | **No se aplica** | No hay un auditor independiente del equipo |
| «GP 2.10 Revisar el estado con la alta gerencia» (p. 12) | **No se aplica** | La presentación del perfil al cliente ya la cubre la tarea b)3) de la ISO |

---

### 2.3 CMMI — Área de proceso Gestión del Riesgo (RSKM)

**Descripción del área en el White Paper («Gestión del Riesgo (RSKM)»):** «Esta área es una evolución de las prácticas básicas de manejo de riesgo incluidas en Planificación del Proyecto (PP) y Monitoreo y Control del Proyecto (PMC) pertenecientes al nivel 2. Aquí se plantea un enfoque sistemático para planear, anticipar y mitigar riesgos para proactivamente minimizar su impacto en el proyecto.» (p. 33)

| Objetivo / práctica (cita textual del White Paper) | Decisión | Aplicación en ProCertify |
|---|---|---|
| **«SG1 Preparar la Gestión del Riesgo»** — «Se establece y mantiene una estrategia para identificar, analizar y mitigar riesgos.» (p. 33) | **Aplica** | Se establecen fuentes, parámetros y estrategia antes de registrar los riesgos del proyecto |
| «SP 1.1 Determinar Fuentes y Categorías de Riesgo» (p. 33) | **Aplica** | Son las categorías del contexto (tarea a)2) de la ISO) |
| «SP 1.2 Definir Parámetros de Riesgo» (p. 33) | **Aplica** | Escalas, umbrales y frecuencias de la sección 2.4 (tarea b)1) de la ISO) |
| «SP 1.3 Establecer una Estrategia para la Gestión del Riesgo» (p. 33) | **Aplica** | Es la estrategia de la tarea a)1) de la ISO, descrita en este documento |
| **«SG2 Identificar y Analizar Riesgos»** — «Los riesgos son identificados y analizados para determinar su importancia relativa.» (p. 33) | **Aplica** | Se identifican, valoran y priorizan los 17 riesgos de la línea base en el registro |
| «SP 2.1 Identificar Riesgos» (p. 33) | **Aplica** | Lluvia de riesgos por categoría (tarea c)1) de la ISO) |
| «SP 2.2 Evaluar, Categorizar y Priorizar Riesgos» (p. 33) | **Aplica** | Nivel = probabilidad × impacto y prioridad según el umbral (tareas c)2) y c)3) de la ISO) |
| **«SG3 Mitigar Riesgos»** — «Los riesgos son manejados y mitigados para reducir su impacto negativo en los objetivos.» (p. 33) | **Aplica parcialmente** | Se formulan los planes de respuesta en planificación; la ejecución de tratamientos queda para los incrementos |
| «SP 3.1 Desarrollar Planes de Mitigación de Riesgo» (p. 33) | **Aplica** | Plan de acción de cada issue `[RSG-XX]` (tareas c)4) y d)1) de la ISO) |
| «SP 3.2 Implementar Planes de Mitigación de Riesgo» (p. 33) | **No se aplica** | Es ejecución del proyecto, por la misma razón que la tarea d)2) de la ISO |

---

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

Los cortes siguen la idea de la matriz vista en clase, adaptada a las tres opciones del formulario: un riesgo es **alto** solo si uno de sus factores es Alto y el otro al menos Medio (6 o 9); Media × Media o Alto × Bajo es **medio** (3 o 4), y el resto es **bajo**. Así no se inflan los riesgos altos con combinaciones de un solo factor fuerte.

---

## 3. Narrativa de implementación: cómo se lleva a cabo el proceso

> El registro reúne diecisiete issues, del #66 al #82, con el label `riesgo` y la vista «Registro de Riesgos» del Project.

> Fuente: ISO/IEC/IEEE 12207:2017(E), *Systems and software engineering — Software life cycle processes*, texto oficial en inglés; las traducciones al español son del equipo. (6.1.1, pp. 24–26; 6.3.2, pp. 40–43; 6.3.4, pp. 44–46; 6.4.4, pp. 66–70; 6.4.5, pp. 71–74; 6.4.9, pp. 82–85).

### 3.1 Preparación, contexto e identificación del registro de riesgos

Para institucionalizar la gestión de riesgos como un proceso administrado (**CMMI GG 2**), `@saandrader19` coordina la ejecución del proceso sobre el plan definido en la sección 2 (**GP 2.2**; ISO/IEC/IEEE 12207:2017 **6.3.4.3 a)1)**; **CMMI SG 1 / SP 1.3**). El equipo dispone como recursos del formulario *Riesgo* del repositorio, la vista *Registro de Riesgos* en el GitHub Project y el tiempo de trabajo conjunto para identificar y revisar amenazas y oportunidades (**GP 2.3**). La responsabilidad operativa se reparte en el campo *Assignee* de cada issue para que ningún riesgo quede sin dueño (**GP 2.4**), mientras que los cuatro integrantes participan en la identificación y el cliente (el docente, en el escenario de licitación) recibe el perfil consolidado en los hitos de beta y versión final (**GP 2.7**, **6.3.4.3 b)3)**).

Con base en los objetivos y restricciones de `04b-Declaracion-Alcance`, las seis interfaces de `02e-Requisitos-Interfaz` y los dos incrementos de `04c-Modelo-Ciclo-Vida`, el equipo definió el contexto de riesgo en cinco categorías de amenazas más las oportunidades (**6.3.4.3 a)2)**; **CMMI SP 1.1**), incorporando de forma explícita los riesgos de los cinco proveedores externos adquiridos en 6.1.1 (`RI-01` a `RI-05`, nota de **a)1)**). Antes de valorar ningún elemento, se fijaron las escalas cualitativas de probabilidad e impacto (1 a 3), el cálculo `nivel = probabilidad × impacto` y los umbrales de atención de la sección 2.4 (**6.3.4.3 b)1)**; **CMMI SP 1.2**).

Recorriendo cada categoría del contexto (**6.3.4.3 c)1)**; **CMMI SG 2 / SP 2.1**) y redactando cada riesgo en formato condición–consecuencia (*«Dado que…, existe la posibilidad de que…»*), se estableció el perfil inicial de **17 riesgos** (**15 amenazas y 2 oportunidades**) en la vista *Registro de Riesgos* (**6.3.4.3 b)2)**):

- **Técnicos y de servicios externos (6 amenazas; etiquetados en los issues como *Servicios externos*, *Técnico* o *Proveedores*):** falsos positivos o fraudes no detectados por el agente antifraude `RI-02` (`#66 [RSG-01]`); posible rechazo del cliente o del organismo de certificación a la advertencia y al registro de pérdida de foco acordados para `RF-34`, o posibilidad de que algún navegador omita el evento (`#67 [RSG-02]`); retraso del entorno de pruebas o cambio de condiciones de los proveedores `RI-01` a `RI-05` (`#80 [RSG-04]`); calificaciones injustas de respuestas abiertas por el servicio de IA `RI-01` (`#76 [RSG-07]`); fallos de cámara o permisos en distintos dispositivos y navegadores (`#70 [RSG-12]`); y errores en el cálculo de comisiones o la dispersión de pagos con `RI-03` (`#74 [RSG-15]`).
- **Rendimiento y disponibilidad (3 amenazas; etiquetados como *Rendimiento* o *Disponibilidad*):** picos de usuarios concurrentes en fechas de examen (`#79 [RSG-03]`); pérdida de conexión doméstica de los candidatos durante la prueba (`#68 [RSG-06]`); y sobrecarga del monitoreo antifraude por encima de los 300 ms fijados en `RNF-16` (`#69 [RSG-08]`).
- **Gestión del proyecto (3 amenazas; etiquetados como *Gestión*):** estimaciones optimistas que impidan alcanzar el 70 % de historias de usuario en la beta del mes 3 (`#75 [RSG-05]`); sobrecosto por cobro por uso de las APIs de IA y antifraude (`#77 [RSG-10]`); y concentración de conocimiento en un equipo de cuatro personas (`#81 [RSG-14]`).
- **Alcance y requisitos (2 amenazas; etiquetados como *Alcance* o *Requisitos*):** solicitudes de cambio de alcance tras aprobar la línea base (`#72 [RSG-11]`) y barreras para que candidatos con discapacidad motora o visual realicen los gestos aleatorios de `RF-35` (`#73 [RSG-13]`).
- **Seguridad y privacidad (1 amenaza; etiquetada como *Seguridad*):** fuga o acceso no autorizado a imágenes de cámara y registros biométricos del antifraude (`#71 [RSG-09]`).
- **Oportunidades (2 riesgos positivos; etiquetados como *Oportunidad*):** adopción de un SDK maduro de reconocimiento facial y de movimiento (`#78 [RSG-16]`) y uso de una librería de componentes React ya compatible con WCAG 2.1 nivel AA (`#82 [RSG-17]`).

### 3.2 Análisis cualitativo, matriz probabilidad × impacto y priorización

Cada riesgo fue valorado cualitativamente en probabilidad e impacto técnico, de cronograma, de costo y de calidad (**6.3.4.3 c)2)**), y contrastado contra los umbrales de la sección 2.4 para establecer su prioridad (**6.3.4.3 c)3)**; **CMMI SP 2.2**). La matriz 3 × 3 resume la distribución completa de la línea base:

| Probabilidad \ Impacto | Bajo (1) | Medio (2) | Alto (3) |
|---|---|---|---|
| **Alta (3)** | **3** *(Medio)*: — | **6** *(Alto)*: `#67 [RSG-02]`, `#68 [RSG-06]` | **9** *(Alto)*: — |
| **Media (2)** | **2** *(Bajo)*: — | **4** *(Medio)*: `#69 [RSG-08]`, `#77 [RSG-10]`, `#72 [RSG-11]`, `#70 [RSG-12]`, `#73 [RSG-13]`, `#81 [RSG-14]`, `#78 [RSG-16]` *(op.)*, `#82 [RSG-17]` *(op.)* | **6** *(Alto)*: `#66 [RSG-01]`, `#79 [RSG-03]`, `#80 [RSG-04]`, `#75 [RSG-05]`, `#76 [RSG-07]` |
| **Baja (1)** | **1** *(Bajo)*: — | **2** *(Bajo)*: — | **3** *(Medio)*: `#71 [RSG-09]`, `#74 [RSG-15]` |

De la matriz se desprenden tres criterios de priorización:

1. **Siete amenazas en banda alta (nivel 6, revisión semanal):** `#66 [RSG-01]`, `#67 [RSG-02]`, `#79 [RSG-03]`, `#80 [RSG-04]`, `#75 [RSG-05]`, `#68 [RSG-06]` y `#76 [RSG-07]`. Cinco combinan probabilidad media con impacto alto sobre la integridad del examen o el hito de la beta; las otras dos (`#67 [RSG-02]` y `#68 [RSG-06]`) tienen probabilidad alta. Para `#67 [RSG-02]`, la imposibilidad de impedir el cambio de pestaña es una restricción conocida y el riesgo es que se rechace el alcance acordado o que falle la detección. `#68 [RSG-06]` depende de la conexión doméstica de los candidatos. Ningún riesgo quedó en nivel 9, pues no se identificaron fallos casi seguros de impacto catastrófico sin contención de diseño.
2. **Diez riesgos en banda media (niveles 3 y 4, revisión quincenal):** seis amenazas de nivel 4 (`#69 [RSG-08]`, `#77 [RSG-10]`, `#72 [RSG-11]`, `#70 [RSG-12]`, `#73 [RSG-13]`, `#81 [RSG-14]`), dos amenazas de nivel 3 (`#71 [RSG-09]`, `#74 [RSG-15]`) y las dos oportunidades de nivel 4 (`#78 [RSG-16]`, `#82 [RSG-17]`). La matriz ordena, pero no decide por sí sola: aunque `#71 [RSG-09]` (fuga de datos biométricos) y `#74 [RSG-15]` (errores de comisiones y dispersión) quedan en nivel 3 por su baja probabilidad, conllevan impacto legal y financiero alto; por ello reciben tratamiento activo y no aceptación pasiva.
3. **Cero riesgos en banda baja (niveles 1 y 2) en la línea base inicial:** el registro priorizó los eventos que requieren estrategia activa antes de construir el sistema. La banda baja sigue vigente en la sección 2.4 para los riesgos menores que aparezcan durante la ejecución y para aquellos cuya exposición disminuya al aplicar sus mitigaciones.

### 3.3 Estrategias de respuesta, planes de acción y responsables

Por estar todos los riesgos por encima del umbral bajo, cada issue incorpora una estrategia y un plan de acción concreto (**6.3.4.3 c)4)**, **d)1)**; **CMMI SG 3 / SP 3.1**):

- **Mitigar (13 amenazas):** es la respuesta principal porque el equipo puede reducir la probabilidad o el impacto desde el diseño, la arquitectura y las pruebas. En `#66 [RSG-01]` el plan preventivo (calibrar sensibilidad en la beta y conservar evidencias del evento) se acompaña de una contingencia operativa para la beta: anular cierres injustificados y reprogramar sin costo mediante revisión manual, mientras el módulo formal de apelaciones (`RF-06`) entra en el Incremento 2 (`04c`). En `#80 [RSG-04]` la mitigación técnica (desarrollar contra simuladores *mock* y preseleccionar proveedores alternos de IA y antifraude) se combina con una transferencia complementaria mediante acuerdos de nivel de servicio y penalizaciones en `6.1.1`. En `#75 [RSG-05]` se contrastan las estimaciones de FPA y Planning Poker, se priorizan las historias del flujo central de certificación en el Incremento 1 y se compara cada semana el avance contra la curva S (`06b`, `6.3.2`). El resto de mitigaciones actúan sobre autoescalado y pruebas de carga (`#79 [RSG-03]`), confirmación del alcance con el cliente y el organismo, pantalla completa según el navegador, advertencia y pruebas del registro de pérdida de foco (`#67 [RSG-02]`), autoguardado cada 5 s verificado con desconexión simulada (`#68 [RSG-06]`), piloto humano–IA y múltiples respuestas esperadas (`#76 [RSG-07]`), procesamiento asíncrono del antifraude (`#69 [RSG-08]`), cifrado con el protocolo TLS 1.3 en tránsito y cifrado en reposo con retención acotada (`#71 [RSG-09]`), topes y alertas de consumo en APIs más reserva de contingencia (`#77 [RSG-10]`), prueba previa de cámara en tres navegadores (`#70 [RSG-12]`), gestos alternativos accesibles (`#73 [RSG-13]`) y rotación de revisión cruzada con documentación al día (`#81 [RSG-14]`).
- **Evitar (1 amenaza):** `#72 [RSG-11]` elimina los cambios informales exigiendo que toda solicitud sobre la línea base se registre en el issue correspondiente (`6.3.5`), se evalúe en cronograma y presupuesto (`6.3.2`) y, si se aprueba, pase al siguiente incremento.
- **Transferir (1 amenaza):** `#74 [RSG-15]` delega el procesamiento y la dispersión de pagos a una pasarela certificada (`RI-03`, `6.1.1`), combinada con conciliación mensual (`RF-11`) y pruebas límite de comisiones (`6.4.9`).
- **Aceptar amenazas (0 riesgos):** ninguna amenaza media o alta se dejó sin tratamiento. Si en una revisión futura los interesados decidieran aceptar una amenaza fuera de umbral, la tarea **6.3.4.3 d)3)** exige tratarla como de alta prioridad y monitorearla continuamente. El plan de ProCertify traduce esa prioridad en la revisión semanal de la sección 2.4.
- **Explotar oportunidades (2 riesgos positivos):** `#78 [RSG-16]` y `#82 [RSG-17]` buscan aprovechar componentes existentes en las ventanas de arquitectura (`6.4.4`, evaluando al menos dos SDK frente a `RNF-16` y `RNF-17`) y diseño (`6.4.5`, evaluando dos librerías React WCAG 2.1 nivel AA y verificándolas en `6.4.9`). Como el desplegable del formulario *Riesgo* solo ofrece opciones de amenazas, en ambos issues se marca «Aceptar» y se deja explícito en el plan de acción que la estrategia real es **Explotar**; por esa razón mantienen revisión quincenal y no entran en la regla de amenazas aceptadas de **d)3)**.

La asignación de responsables (**GP 2.4**) se distribuyó de forma equilibrada entre los cuatro integrantes, según su cercanía con los módulos y procesos afectados:

| Responsable (Assignee) | Riesgos asignados | Cantidad y niveles | Foco principal |
|---|---|---|---|
| `@saandrader19` | `#66 [RSG-01]`, `#67 [RSG-02]`, `#68 [RSG-06]`, `#69 [RSG-08]`, `#70 [RSG-12]` | 5 (3 altos, 2 medios) | Examen, antifraude y navegador (`[MOD-04]`, `[MOD-05]`, `RI-02`, `RI-06`) |
| `@pdanna632` | `#71 [RSG-09]`, `#72 [RSG-11]`, `#73 [RSG-13]`, `#74 [RSG-15]` | 4 (4 medios) | Seguridad biométrica, alcance, accesibilidad y pagos (`[MOD-10]`, `RI-03`, contrato) |
| `@jangelz-unal` | `#79 [RSG-03]`, `#80 [RSG-04]`, `#81 [RSG-14]`, `#82 [RSG-17]` *(op.)* | 4 (2 altos, 2 medios) | Concurrencia, proveedores externos, conocimiento del equipo y frontend React |
| `@sgutierrezbe` | `#75 [RSG-05]`, `#76 [RSG-07]`, `#77 [RSG-10]`, `#78 [RSG-16]` *(op.)* | 4 (2 altos, 2 medios) | Estimación/cronograma, calificación por IA (`[MOD-06]`), costos de APIs (`06b`) y SDK antifraude |

Conforme al alcance de planificación declarado en las secciones 2.1 y 2.3, la ejecución real de los planes de tratamiento (**6.3.4.3 d)2)** y **CMMI SP 3.2**) no se realiza en esta entrega: los planes quedan preparados, asignados y conectados con el cronograma (`[ACT-XX]`), el presupuesto (`06b-Presupuesto-Curva-S`) y el contrato (`08b-Contrato`) para ejecutarse a lo largo de los dos incrementos.

### 3.4 Disparadores y plan de monitoreo y control

Dado que el formulario *Riesgo* no tiene un campo separado para disparadores (*triggers*), cada riesgo queda asociado a una señal observable que indica cuándo activar una contingencia o corregir el rumbo durante la ejecución (**6.3.4.3 e)1)**):

| Riesgo | Nivel y frecuencia | Disparador operativo | Respuesta al activarse / momento de control |
|---|---|---|---|
| `#66 [RSG-01]` | Alto (6) · Semanal | Alertas falsas recurrentes o reclamos por cierre injustificado con nota 0 (`RF-36`) durante la beta | Recalibrar sensibilidad con `RI-02`; anular cierres injustos y reprogramar sin costo (revisión manual en beta; `RF-06` en Inc. 2) |
| `#67 [RSG-02]` | Alto (6) · Semanal | Objeción del cliente o del organismo de certificación al alcance de `RF-34` u omisión de un evento de pérdida de foco en Chromium, Firefox o Safari | Confirmar el alcance en `#60 [RF-34]` y verificar la advertencia y el registro de pérdida de foco en `6.4.5` y `6.4.9` |
| `#79 [RSG-03]` | Alto (6) · Semanal | En pruebas de carga previas a la beta, carga > 2 s (`RNF-01`), disponibilidad < 99,9 % (`RNF-03`) o degradación bajo concurrencia (`RNF-02`) | Ajustar políticas de autoescalado (`6.2.2`) y limitar cupos por franja horaria en `RF-29` |
| `#80 [RSG-04]` | Alto (6) · Semanal | Retraso en entrega de sandbox o aviso de cambio de API, límites o tarifas por parte de un proveedor (`RI-01`–`RI-05`) | Avanzar sobre simuladores *mock*, activar cláusulas de SLA (`6.1.1`) o pasar al proveedor alterno preevaluado |
| `#75 [RSG-05]` | Alto (6) · Semanal | Desviación semanal en la curva S (`06b`, `6.3.2`) que comprometa llegar al mes 3 con ≥ 70 % de las historias de usuario | Priorizar historias del flujo principal de certificación en el Inc. 1 y reasignar carga entre integrantes |
| `#68 [RSG-06]` | Alto (6) · Semanal | En pruebas de desconexión simulada (`6.4.9`), pérdida de respuestas superior a 5 s (`RNF-18`) o cierre sin envío del último autoguardado (`RF-32`) | Corregir persistencia del autoguardado (`RF-31`) y verificar aviso previo de estabilidad de red antes de la beta |
| `#76 [RSG-07]` | Alto (6) · Semanal | Baja concordancia entre la IA (`RI-01`, umbral > 70 %) y evaluadores humanos en el piloto previo a la beta | Ampliar el conjunto de respuestas esperadas por pregunta con los organismos y habilitar apelaciones (`RF-06`) en el Inc. 2 |
| `#69 [RSG-08]` | Medio (4) · Quincenal | Medición en el prototipo integrado (`6.4.8`) con sobrecarga del antifraude > 300 ms (`RNF-16`) o carga total > 2 s (`RNF-01`) | Separar el envío de video en flujo asíncrono y reducir frecuencia o resolución de capturas con el proveedor |
| `#71 [RSG-09]` | Medio (3) · Quincenal | Hallazgo en verificación de seguridad (`6.4.9`) sin TLS 1.3 (`RNF-05`), sin cifrado en reposo, sin bitácora de acceso (`RNF-17`) o sin plazo de retención | Bloquear salida del incremento hasta corregir cifrado, permisos restringidos a apelaciones y política de borrado |
| `#77 [RSG-10]` | Medio (4) · Quincenal | Alertas de facturación en los paneles de `RI-01`/`RI-02` o proyección por examen superior al costo estimado en `06b` | Ajustar topes de consumo en los proveedores y gestionar el uso de la reserva de contingencia en `6.3.2` |
| `#72 [RSG-11]` | Medio (4) · Quincenal | Cualquier solicitud de cambio o adición sobre un requisito en línea base | Abrir evaluación formal en el issue (`6.3.5` y `6.3.2`) y programar el cambio aprobado para el siguiente incremento |
| `#70 [RSG-12]` | Medio (4) · Quincenal | Fallo al solicitar cámara o permisos (`RI-06`) en alguno de los navegadores soportados (`RNF-11`) durante pruebas | Ajustar el manejo de permisos en el cliente, publicar requisitos mínimos y exigir prueba previa de cámara |
| `#73 [RSG-13]` | Medio (4) · Quincenal | Barrera reportada en verificación WCAG 2.1 nivel AA (`RNF-10`) o en prueba beta con usuario con discapacidad frente a `RF-35` | Activar gestos alternativos declarables al programar el examen y verificar subtítulos/texto en pantalla |
| `#81 [RSG-14]` | Medio (4) · Quincenal | Ausencia prevista o real de un integrante por más de una semana o atraso simultáneo de sus paquetes asignados | Reasignar tareas en el Project apoyándose en el par de revisión cruzada y en la documentación de la wiki (`6.3.2`, `6.3.8`) |
| `#74 [RSG-15]` | Medio (3) · Quincenal | Diferencia en pruebas límite de comisiones (`6.4.9`) o en la conciliación mensual frente a reportes de `RI-03` (`RF-11`) | Detener dispersiones afectadas, corregir cálculo y escalar al proveedor de pasarela según acuerdo (`6.1.1`) |
| `#78 [RSG-16]` *(op.)* | Medio (4) · Quincenal | Ventana de arquitectura del Inc. 1 (`6.4.4`): evaluación de al menos dos SDK antifraude frente a `RNF-16` y `RNF-17` | Si un SDK cumple umbrales y ahorra integración, adoptarlo y documentar la decisión; si no, cerrar oportunidad |
| `#82 [RSG-17]` *(op.)* | Medio (4) · Quincenal | Ventana de diseño del Inc. 1 (`6.4.5`): evaluación de dos librerías de componentes React accesibles | Si cumple WCAG 2.1 nivel AA (`RNF-10`) y aporta a `RNF-07`, adoptarla y verificarla en `6.4.9`; si no, cerrar oportunidad |

El monitoreo sigue una rutina fija a lo largo del ciclo de vida incremental (**GP 2.8**, **6.3.4.3 e)1)**): cada semana el equipo dedica 10 a 15 minutos a revisar los siete riesgos altos y sus disparadores; cada quince días revisa los diez riesgos medios; y al arrancar el Incremento 1 y el Incremento 2 (tras validar la beta) realiza una revisión completa del perfil. Para medir si los tratamientos están funcionando (**6.3.4.3 e)2)**), en cada corte se compara el nivel `P × I` de cada riesgo antes y después de aplicar las acciones y se sigue el perfil en dos dimensiones separadas —**sin sumar puntajes ordinales `P × I`**, pues son categorías cualitativas no aditivas—: (1) el **conteo de amenazas abiertas por banda** (línea base: 7 en banda alta, 8 en banda media y 0 en banda baja, llevando las 2 oportunidades aparte), buscando bajar amenazas de banda o cerrarlas; y (2) la evolución del **Valor Monetario Esperado (VME) residual** de las 15 amenazas monetizadas en `06b-Presupuesto-Curva-S` (línea base `Rc` = COP 12.181.000, excluyendo oportunidades), recalculado cuando cambia la probabilidad residual o el estado de cada amenaza. En cada sesión se formula además la pregunta explícita de si surgieron nuevas fuentes de riesgo —por ejemplo, a partir de pruebas de integración o hallazgos de la beta— para registrarlas como nuevos issues `[RSG-XX]` y cerrar los riesgos vencidos (**6.3.4.3 e)3)**).

Para preservar la trazabilidad y el control de configuración (**CMMI GP 2.6**), ningún integrante modifica en silencio la probabilidad, el impacto, la estrategia o el estado de un riesgo: toda actualización se respalda con un comentario en el issue explicando qué cambió y qué evidencia lo sustenta. Cuando un tratamiento o la activación de una contingencia exige mover fechas, reasignar horas o consumir reserva de contingencia, el responsable coordina la decisión a través de **6.3.2 Evaluación y control del proyecto** (**6.3.4.3 d)4)**). El perfil actualizado queda visible en todo momento en la vista *Registro de Riesgos* del Project y se entrega al cliente en los dos hitos formales del proyecto: la aceptación de la beta en el mes 3 y la entrega final en el mes 6 (**6.3.4.3 b)3)**, **GP 2.7**).

---

> El Registro de Riesgos completo (causa, efecto, responsable, análisis
> cualitativo, estrategia, plan de acción) se lleva como **Issues** con
> label `riesgo` — ver vista "Registro de Riesgos" en el Project.
