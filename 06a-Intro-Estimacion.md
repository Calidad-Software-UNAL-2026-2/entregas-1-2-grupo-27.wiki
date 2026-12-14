# Paso 6.1 — Introducción a Estimación, Cronograma y Presupuesto

Líder del tailoring T6: Juan Pablo Angel (@jangelz-unal). Revisor: Samuel Andrade (@saandrader19).

ProCertify se estima como una plataforma completa, con una frontera funcional común y dos incrementos. El FPA dimensiona las funciones; el Planning Poker contrasta su distribución relativa entre módulos. Las horas se asignan a paquetes de la EDT, se separan de sus duraciones y alimentan una red PERT/CPM y un presupuesto en COP. El plazo se mantiene en seis meses, con beta al tercer mes; una estimación que no quepa debe declararse y revisarse antes de comprometer la oferta.

## Desarrollo del tailoring

### ISO/IEC/IEEE 12207:2017: 6.3.1 Planificación del proyecto

El Paso 4 ya define alcance, EDT y ciclo de vida mediante 6.3.1.3 a). Este ejercicio desarrolla 6.3.1.3 b), que [[04a-Tailoring-Normativo-Planificacion-Proyecto]] difiere expresamente al Paso 6. Se conserva 6.3.1 como proceso principal porque transforma alcance y estimaciones en compromisos de tiempo, recursos y costo.

**6.3.1.1** «The purpose of the Project Planning process is to produce and coordinate effective and workable plans.» *(Trad.: «El propósito del proceso de Planificación del Proyecto es producir y coordinar planes efectivos y viables.»)*

> Fuente: ISO/IEC/IEEE 12207:2017(E), *Systems and software engineering — Software life cycle processes*, texto oficial en inglés; las traducciones al español son del equipo. (6.3.1, pp. 38–40).

| Cláusula y cita textual | Decisión y adaptación en ProCertify | Evidencia |
|---|---|---|
| **6.3.1.3 b) 1)** «Define and maintain a project schedule based on management and technical objectives and work estimates.» *(Trad.: «Definir y mantener un cronograma del proyecto basado en los objetivos de gestión y técnicos y en las estimaciones de trabajo.»)* | Se aplica. Derivar 24 ACT de 16 paquetes EDT; estimar O/M/P en días, calcular PERT/CPM y verificar carga por persona. La actualización se hace por control de cambios, sin bajar estimaciones para cuadrar fechas. | `cronograma-PERT-CPM.xlsx`, issues de actividad y vista Roadmap del Project #22. |
| **6.3.1.3 b) 2)** «Define achievement criteria for the life cycle stage decision gates, delivery dates and major dependencies on external inputs or outputs.» *(Trad.: «Definir los criterios de logro para las compuertas de decisión de las etapas del ciclo de vida, las fechas de entrega y las dependencias principales de entradas o salidas externas.»)* | Se aplica. M1–M4 tienen fecha y criterio; M3 exige ≥ 26 de 36 HU resueltas (70 %; 27 planificadas) y una cuenta de cada tipo. Sandboxes y nube son entradas explícitas de integración, no actividades supuestas fuera de la red. | [[08b-Contrato]] (hitos M1–M4); ACT-02/04 → ACT-10 y ACT-14/15 → ACT-19; Anexo 1 del contrato. |
| **6.3.1.3 b) 3)** «Define the costs and plan a budget.» *(Trad.: «Definir los costos y planificar un presupuesto.»)* | Se aplica. Horas por rol × tarifa, nube, consumo API y garantía; contingencia por VME y gestión separadas. El precio agrega un honorario declarado. | [[06b-Presupuesto-Curva-S]], libro con fórmulas y curva semanal. |
| **6.3.1.3 b) 4)** «Define roles, responsibilities, accountabilities, and authorities.» *(Trad.: «Definir los roles, las responsabilidades, las obligaciones de rendición de cuentas y las autoridades.»)* | Se aplica con cuatro personas que pueden asumir varios roles. El responsable del ACT coordina y la hoja desglosa quién aporta horas. No se presume una persona adicional por cada rol. | Cabeceras ACT; Carga-diaria y Carga-roles; responsables de publicación/revisión. |
| **6.3.1.3 b) 5)** «Define the infrastructure and services required.» *(Trad.: «Definir la infraestructura y los servicios requeridos.»)* | Se aplica. Entorno de nube, CI, respaldos, monitoreo y servicios RI-01…06 con sus límites. Se cotizan antes de comprometerlos. | ACT-04/15 y costos de infraestructura en 06b. |
| **6.3.1.3 b) 6)** «Plan the acquisition of materials and enabling systems and services supplied from outside the project.» *(Trad.: «Planificar la adquisición de materiales y de sistemas y servicios habilitantes suministrados desde fuera del proyecto.»)* | Se aplica a APIs y nube; los equipos de trabajo están incluidos en las tarifas supuestas. No se inventa una compra de hardware ni se promete que una API ya esté contratada. | ACT-02/14; consumo y tope de APIs; proceso 6.1.1 en [[07e-Proceso-Adquisicion]]. |
| **6.3.1.3 b) 7)** «Generate and communicate a plan for project and technical management and execution, including reviews.» *(Trad.: «Elaborar y comunicar un plan para la gestión y la ejecución del proyecto y de sus actividades técnicas, que incluya las revisiones.»)* | Se aplica. Consolidar alcance, riesgos, recursos, cronograma, presupuesto y aceptación en el PMP, referenciando los artefactos detallados. | [[08a-PMP]], 06a/06b y contrato 08b. |

6.3.1.3 a) se reutiliza desde el Paso 4; no se repite ni se elimina. 6.3.1.3 c), activación, queda diferida hasta adjudicación y aprobación del cliente: esta entrega prepara una licitación y no demuestra autorización real, contratación ni ejecución. No se agregan procesos operativos de mantenimiento a la red de desarrollo; la garantía posterior sí se provisiona por ser obligación del precio fijo.

### CMMI: Planificación del Proyecto (PP)

Se seleccionan objetivos y prácticas específicos que completan 6.3.1. Las citas son textuales de *Una introducción a CMMI* (material del curso); la columna Fuente indica la página.

| Objetivo / práctica y cita textual | Fuente | Adaptación y evidencia |
|---|---|---|
| PP SG 1: «Establecer estimaciones» | p. 17 | Tamaño FPA, consenso de Poker y estimaciones O/M/P. |
| PP SP 1.2: «Estimar atributos de las tareas y de los productos del proyecto» | p. 17 | PF por función/módulo, duración en días y horas por ACT, con trazabilidad a RF/RI. |
| PP SP 1.4: «Estimar esfuerzo y costo del proyecto» | p. 17 | 10 h/PF declarado como supuesto y presupuesto ascendente; análisis de sensibilidad. |
| PP SG 2: «Desarrollar el plan de proyecto» | p. 17 | Cronograma, costo y responsables forman la línea base que se somete a aprobación del cliente. |
| PP SP 2.1: «Establecer el cronograma y el presupuesto del proyecto» | p. 17 | PERT/CPM, hitos y curva S con las reservas diferenciadas. |
| PP SP 2.2: «Identificar los riesgos del proyecto» | p. 17 | Reutilizar el registro de T5; relacionar reservas con amenazas, sin repetir el tailoring de riesgos. |
| PP SP 2.4: «Planificar recursos necesarios para el proyecto» | p. 17 | Distribuir horas por persona; comprobar ≤8 h/día, ≤40 h/semana y ≤960 h de desarrollo por persona. |
| PP SP 2.6: «Planificar la participación de los interesados en el proyecto» | p. 17 | Reservar agenda del cliente para validación beta/final y para aceptación de M1/M2; falta confirmar disponibilidad. |
| PP SP 2.7: «Establecer el plan del proyecto» | p. 17 | Integrar la propuesta en PMP y contrato, sin duplicar tablas maestras. |
| PP SG 3: «Obtener el compromiso de los interesados acerca del plan de proyecto» | p. 17 | Se prepara el compromiso; no se declara obtenido antes de revisión del equipo/cliente. |
| PP SP 3.2: «Ajustar el plan de proyecto para reflejar recursos estimados vs. disponibles» | p. 17 | Contrastar horas, capacidad y sensibilidad; declarar la exposición de la beta. No bajar productividad o alcance sin acuerdo. |
| PP SP 3.3: «Obtener compromisos respecto al plan» | p. 17 | Aprobación del equipo y, en el escenario de adjudicación, del cliente y los proveedores. |

PP SP 1.1 y 1.3 se mantienen desde el Paso 4 (alcance y dos incrementos); SP 2.3 se enlaza con la gestión de configuración del PMP, SP 2.5 con los supuestos de experiencia y revisión técnica, y SP 3.1 con la revisión conjunta de alcance, riesgos y contrato. Aquí se profundiza en estimación, cronograma y presupuesto, sin afirmar que se evalúa toda un área CMMI o que el proyecto obtiene un nivel de madurez.

### CMMI: Monitoreo y Control del Proyecto (PMC)

Se prepara un seguimiento acotado para conservar el plan durante la ejecución; todavía no existen datos reales de avance/costo.

| Objetivo / práctica y cita textual | Fuente | Adaptación |
|---|---|---|
| PMC SG 1: «Monitorear el Proyecto» | p. 18 | Revisar semanalmente avance aceptado, costo y hitos frente a la propuesta aprobada. |
| PMC SP 1.1: «Monitorear los parámetros de planificación del proyecto» | p. 18 | Comparar horas/costo real y fechas con el cronograma y la curva S. No confundir gasto alto con avance alto. |
| PMC SP 1.3: «Monitorear los riesgos del proyecto» | p. 18 | Revisar RSG-05, proveedores y consumo API; actualizar escenarios de Rc con evidencia. |
| PMC SP 1.7: «Conducir revisiones de cumplimiento de hitos» | p. 18 | Revisar criterios M1–M4 y registrar aceptación u observaciones. |
| PMC SG 2: «Gestionar Acciones Correctivas» | p. 18 | Registrar desviación, decisión, responsable y comprobación del resultado. |
| PMC SP 2.1: «Analizar temas pendientes»; SP 2.2: «Ejecutar acciones correctivas»; SP 2.3: «Administrar acciones correctivas» | p. 18 | Replanificar detalle/carga ante desviaciones; usar Rc contra un riesgo identificado y aprobar cambios de línea base. No borrar el plan anterior para ocultar el atraso. |

PMC se adapta a una revisión semanal y a las cuatro compuertas; no se crean reportes diarios ni un sistema EVM sin datos de ejecución. Las prácticas de compromisos, datos e interesados se revisarán junto al PMP.

### Objetivo y prácticas genéricas

El objetivo es «GG 2 Institucionalizar un proceso administrado» (*Una introducción a CMMI*, p. 12). Se seleccionan las prácticas siguientes; la cita literal es el nombre que aparece en la fuente.

| Cita textual | Fuente | Aplicación ajustada al equipo |
|---|---|---|
| GP 2.2 «Planificar el proceso» | p. 12 | Este método de estimación, actualización y aprobación. |
| GP 2.3 «Proveer Recursos» | p. 12 | Cuatro integrantes, libros de cálculo reproducibles y el Project del equipo. |
| GP 2.4 «Asignar responsabilidades» | p. 12 | Juan Pablo lidera T6/FPA; Samuel Gutierrez, cronograma/presupuesto; revisión cruzada indicada en cabeceras. |
| GP 2.6 «Administrar la configuración» | p. 12 | Conservar línea base y fuentes; publicar versiones aprobadas y registrar cambios. |
| GP 2.7 «Identificar e involucrar a los interesados» | p. 12 | Sesión de Poker con los cuatro integrantes y agenda de validación del cliente. |
| GP 2.8 «Monitorear y controlar los procesos» | p. 12 | Seguimiento semanal planeado con avance/costo y acciones de PMC. |
| GP 2.9 «Evaluar adhesión objetivamente» | p. 12 | Revisor distinto del autor contrasta resultados, fórmulas y rúbrica. |
| GP 2.10 «Revisar el estado con la alta gerencia» | p. 12 | Presentar capacidad, riesgo de beta y precio al comité de licitación/cliente antes de comprometerlos. |

GP 2.1 no se desarrolla como política corporativa en un ejercicio académico y GP 2.5 no cuenta con capacitación real acreditada: se mantiene como necesidad si el equipo no puede justificar la experiencia que supone la tasa elegida. Esta adaptación reduce formalidad documental, conserva revisión y trazabilidad y evita declarar actividades que no han ocurrido.

### Narrativa consolidada de implementación

Para preparar la oferta de ProCertify, Juan Pablo tomará el alcance, la EDT y los dos incrementos de [[04a-Tailoring-Normativo-Planificacion-Proyecto]] y [[04c-Modelo-Ciclo-Vida]] (ISO 6.3.1.3 a); PP SP 1.1 y 1.3). Con los cuatro integrantes dimensionará las funciones mediante FPA, contrastará su distribución en una sesión de Poker y revisará atributos, esfuerzo y costo antes de comprometer la tasa supuesta de 10 h/PF (PP SG 1, SP 1.2 y 1.4). Samuel Gutierrez distribuirá esas horas en las 24 ACT y comprobará duraciones, dependencias y capacidad; así, la integración beta ACT-10 solo podrá arrancar con los sandboxes de ACT-02 y el entorno de ACT-04 disponibles. El cronograma propuesto, los hitos M1–M4 con sus criterios —incluido M3 con al menos 26 de 36 HU aceptadas—, el presupuesto, los roles y autoridades, la infraestructura, las adquisiciones de APIs/nube y su consolidación en [[08a-PMP]] concretan, respectivamente, ISO 6.3.1.3 b) 1)–7) y el propósito de coordinación y viabilidad de 6.3.1.1. La línea base reunirá cronograma, curva S, reservas ligadas a riesgos, carga por persona y agenda de aceptación del cliente (PP SG 2; SP 2.1, 2.2, 2.4, 2.6 y 2.7); la configuración y la experiencia requerida se revisarán con el PMP (PP SP 2.3 y 2.5). Antes de aprobarla, el equipo revisará conjuntamente alcance, riesgos y contrato, conciliará recursos estimados y disponibles y solicitará compromisos del equipo, cliente y proveedores (PP SG 3; SP 3.1–3.3). Si no hay capacidad o evidencia suficiente para la beta, declarará la exposición y negociará el ajuste; la activación de ISO 6.3.1.3 c) seguirá diferida hasta adjudicación y aprobación.

Durante la ejecución prevista, el equipo comparará cada semana horas, costos y fechas con la línea base, revisará RSG-05 y el consumo de APIs, y comprobará los criterios de aceptación en las cuatro compuertas (PMC SG 1; SP 1.1, 1.3 y 1.7). Por ejemplo, si el proveedor de antifraude retrasa su sandbox y amenaza ACT-10, analizará el atraso, decidirá una respuesta con responsable y fecha, ejecutará la acción y verificará su cierre (PMC SG 2; SP 2.1–2.3). Podrá usar mocks como mitigación prevista y evaluar el proveedor alterno; cualquier consumo de Rc deberá corresponder a un riesgo identificado y cualquier cambio de línea base requerirá aprobación. Se conservará el plan anterior para comprobar el efecto de la corrección, sin presentar gasto como avance ni trasladar a la beta la reserva final.

Para sostener ese modo de trabajo como proceso administrado (GG 2), Juan Pablo documentará el método de estimación y revisión (GP 2.2), el equipo dispondrá de hojas de cálculo y Project con capacidad por confirmar (GP 2.3), y cada ACT y artefacto tendrá responsable y revisor distinto del autor (GP 2.4). Las versiones aprobadas y sus cambios se conservarán bajo configuración (GP 2.6); los cuatro integrantes participarán en Poker y el cliente en aceptación (GP 2.7). El seguimiento semanal y las acciones de PMC permitirán controlar el proceso (GP 2.8), la revisión cruzada contrastará fórmulas y rúbrica (GP 2.9), y el comité de licitación/cliente recibirá el estado de capacidad, riesgo de beta y precio antes de asumir compromisos (GP 2.10).

---

## Estimación de esfuerzos (FPA + Planning Poker)

Los libros de cálculo están en `docs/adjuntos/` del repositorio:

| Libro | Contenido |
|---|---|
| [`estimacion-FPA-PlanningPoker.xlsx`](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27/blob/main/docs/adjuntos/estimacion-FPA-PlanningPoker.xlsx) | Funciones EI/EO/EQ con DET/FTR, ILF/EIF con DET/RET, complejidad, pesos, los 14 factores generales, esfuerzo y Planning Poker |
| [`cronograma-PERT-CPM.xlsx`](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27/blob/main/docs/adjuntos/cronograma-PERT-CPM.xlsx) | PERT, ruta crítica, semanas y carga por persona |
| [`presupuesto-curva-s.xlsx`](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27/blob/main/docs/adjuntos/presupuesto-curva-s.xlsx) | Costos, reservas y curva S (ver [[06b-Presupuesto-Curva-S]]) |

La frontera es ProCertify: no se cuentan funciones por cada comunicación entre microservicios, y la cámara del navegador (RI-06) no es un EIF.

### Resumen de resultados

| Técnica | Resultado | Observaciones |
|---|---|---|
| FPA | 64 funciones: 32 EI, 7 EO, 10 EQ, 10 ILF y 5 EIF; 295 PF sin ajustar. TDI 49; VAF 1,14; 336,30 PF ajustados; 3363,00 h-persona a 10 h/PF. | 21,02 meses-persona a 160 h/mes. |
| Planning Poker | Sesión del 13-dic-2026 con los cuatro integrantes: una ronda de votación de las 36 HU y, tras discutir los votos, consenso acordado por el equipo para cada historia, con sus supuestos; RF-02 y RF-05 se votaron una segunda vez. Total: **570 puntos**. | RF-30 y RF-35 (100) son épicas que se dividen antes de planear sprints. El equipo no siguió las referencias propuestas: votó RF-04 = 1 y RF-13 = 40. Detalle en la pestaña `Poker-Votacion`. |

La tasa elegida es el extremo inferior del intervalo 10–15 h/PF para sistema empresarial mediano de Sesión 06, diap. 53, por la compra de IA, antifraude, 2FA, correo y pasarela, y reutilización de componentes. A 12 h/PF el esfuerzo sube a 4035,60 h y a 15 h/PF a 5044,50 h, por encima de 3840 h convencionales (4 × 6 × 160). El techo compatible es aproximadamente 11,42 h/PF.

Los pesos son los de la Sesión 06 (diap. 49) y las tablas de complejidad por DET, FTR y RET son las del conteo de puntos de función (método IFPUG, normalizado como ISO/IEC 20926; ver el material del curso sobre métricas de tamaño). Los cinco EIF son datos de proveedores externos que ProCertify consulta.

Para Poker se usa la escala 0, 1, 2, 3, 5, 8, 13, 20, 40 y 100; «?» pide aclaración. Se registran asistentes, votos simultáneos por ronda, razones de diferencias (columna Supuestos) y consenso final en la pestaña `Poker-Votacion` del libro.

### Comparación por distribución relativa

Se suman los consensos por módulo e incremento y se compara la proporción de puntos de Poker con la proporción de PF sin ajustar. No se convierten puntos a horas ni se promedian PF con puntos.

En la comparación relativa, el Poker concentra el tamaño en el examen y el antifraude (`MOD-04` y `MOD-05`: 46,0 % de los puntos frente a 15,3 % de los PF) y le da mucho menos a registro y pagos (`MOD-01`, `MOD-10`). La razón es que la FPA cuenta datos y transacciones, que abundan en registro y pagos, mientras el equipo votó la incertidumbre técnica: motor adaptativo (`RF-30`), video en tiempo real con `RI-02` (`RF-35`) y límites del navegador (`RF-34`, `RSG-02`). Por incremento, la beta reúne 83,5 % de los puntos frente a 67,8 % de los PF. La FPA sigue dando el total estimado de horas. El contraste muestra que el riesgo de plazo está en la beta (`RSG-05`, probabilidad de 50 % del hito M3) y que `MOD-04` y `MOD-05` necesitan las primeras revisiones de esfuerzo y la división de `RF-30` y `RF-35`.

| Módulo | PF sin ajustar | Proporción FPA | Proporción Poker | Diferencia en puntos porcentuales |
|---|---:|---:|---|---|
| MOD-01 | 51 | 17,3 % | 1,6 % (9 pts) | −15,7 |
| MOD-02 | 35 | 11,9 % | 6,0 % (34 pts) | −5,9 |
| MOD-03 | 17 | 5,8 % | 4,6 % (26 pts) | −1,2 |
| MOD-04 | 23 | 7,8 % | 20,9 % (119 pts) | +13,1 |
| MOD-05 | 22 | 7,5 % | 25,1 % (143 pts) | +17,6 |
| MOD-06 | 24 | 8,1 % | 9,8 % (56 pts) | +1,7 |
| MOD-07 | 23 | 7,8 % | 6,0 % (34 pts) | −1,8 |
| MOD-08 | 22 | 7,5 % | 14,2 % (81 pts) | +6,8 |
| MOD-09 | 39 | 13,2 % | 7,4 % (42 pts) | −5,9 |
| MOD-10 | 39 | 13,2 % | 4,6 % (26 pts) | −8,7 |
| Total | 295 | 100,0 % | 100,0 % (570 pts) | — |

| Incremento | HU de primera entrega | PF sin ajustar | Proporción FPA | Proporción Poker |
|---|---:|---:|---:|---|
| 1: beta | 27 | 200 | 67,8 % | 83,5 % (476 pts) |
| 2: final | 9 | 95 | 32,2 % | 16,5 % (94 pts) |

El 75 % (27 de 36 HU) es el alcance planificado de la beta —con umbral contractual mínimo de aceptación de ≥ 26 de 36 HU (70 %) resueltas en beta según `08b`, cláusulas 1.3 y 8.1, y criterios diferidos en el Anexo 1, sección C—; el 67,8 % de PF dimensiona funciones de primera entrega y no es un criterio alternativo de aceptación. MOD-00 no añade funciones por sus RNF, aunque sus trabajos transversales consumen horas. RF compartidos con material/apelaciones se completan en el Inc. 2 conforme a 04c; la beta requiere acuerdo de revisión manual provisional de apelaciones.

### Cronograma y presupuesto

La FPA distribuye 3.363 h por proporción de puntos de función (2.280 h en el Incremento 1 y 1.083 h en el Incremento 2), mientras el cronograma asigna 1.920 h hasta la beta y 1.432 h después porque el Incremento 2 concentra más trabajo de integración, verificación y cierre del que refleja ese reparto proporcional. Las 24 actividades suman 3.352 h, una diferencia de 11 h (0,3 %) que cubre la reserva de contingencia asociada a `#75 [RSG-05]`. El plan va del 11-ene al 9-jul-2027 (26 semanas, cinco días hábiles por semana, sin modelar festivos). La beta vence el 9-abr, semana 13; el Inc. 2 protege el cierre con diez días de reserva de plazo que no comprometen horas automáticamente. El detalle PERT, las fechas, la carga y la ruta crítica están en [`cronograma-PERT-CPM.xlsx`](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27/blob/main/docs/adjuntos/cronograma-PERT-CPM.xlsx) y en los issues de actividad. El Gantt está en la vista Roadmap del Project #22.

La beta conserva media de 65 días, σ = 3,6056 d y probabilidad aproximada de 50 % por ruta dominante. No se demostró un colchón de cuatro días con la red y el desglose actuales; su viabilidad depende de las hipótesis de productividad y participación del cliente. En [[06b-Presupuesto-Curva-S]] se resumen las alternativas evaluadas para M3 y la respuesta a `#75 [RSG-05]`. El cierre tiene aproximadamente 97,38 % bajo una aproximación normal con reserva consumible, no una probabilidad conjunta de la red.

El costo estimado C es **COP 206.120.000**, incluida garantía de 90 días. Rc es **COP 12.181.000**; la línea base es **COP 218.301.000**. Rg corresponde a **COP 21.830.100** (10 % de la línea base), con presupuesto total de **COP 240.131.100**. Un honorario comercial de 10 %, **COP 24.013.110**, lleva el precio a **COP 264.144.210**, el mismo del contrato ([[08b-Contrato]]). [[06b-Presupuesto-Curva-S]] contiene los supuestos, 15 VME, fórmulas, pagos 20/20/30/30 y tope de APIs; la curva termina en la línea base y muestra aparte el techo del presupuesto total.

Fuentes: rúbrica E1, Paso 6; *Una introducción a CMMI* (pp. 12, 17–18); Sesión 06 (diap. 12–13, 49, 51–53 y 65); guía de Planning Poker del curso.

---

El cronograma está en el Project del equipo, vista Roadmap. El presupuesto y la curva S se documentan en [[06b-Presupuesto-Curva-S]].
