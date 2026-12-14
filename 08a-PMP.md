# Entrega 2 · Paso 6 — Plan de Gestión del Proyecto (PMP) de ProCertify — v2.0

## Historial de revisiones

| Versión | Fecha de entrega | Entrega | Consolida | Revisa | Secciones que cambiaron y motivo |
|---|---|---|---|---|---|
| v1.0 | 2026-12-14 | Entrega 1 | @jangelz-unal | @saandrader19 | Versión inicial consolidada de la Entrega 1 |
| v2.0 | 2026-12-14 | Entrega 2 | @jangelz-unal | @saandrader19 | 5.1.2: integra E2 y control de versiones; 5.2–5.3: referencias y términos de calidad; 5.4, 5.4.2, 5.4.4 y 5.4.5: PDCA, tres prácticas, herramientas y aceptación informada por medidas; 5.5.2.2–5.5.2.4: calendario de revisión, capacidad y necesidad simulada de 30 h sujeta a aprobación si se ejecuta el piloto; 5.6 y 5.6.1–5.6.6: trazabilidad, cambios, controles de calidad y proveedores; 5.8 y 5.8.4–5.8.9: registros, 4 CAR/8 MED, 3 medidas de uso, 9 KPI, compuerta RNF y cambios de Actuar en 07d; 5.10: soportes, revisión cruzada y brechas actualizadas. La versión incluye los ajustes de la revisión cruzada del 14-dic-2026. |

**Identificación:** ProCertify, grupo 27, Calidad de Software, Universidad Nacional de Colombia, sede Medellín, período 2026-2. Responsable de consolidación: Juan Pablo Angel. Revisor: Samuel Andrade (@saandrader19).

**Versión v2.0.** Actualización del PMP para la Entrega 2 del 14 de diciembre de 2026. Integra el plan de calidad y conserva la v1.0 en el historial.

El índice sigue la numeración y los títulos en español de la cláusula 5 según la tabla de contenido pública de ISO/IEC/IEEE 16326:2009. La revisión con el texto íntegro de la norma figura como brecha en B-04. Los estados expresan cobertura documental de la planificación: **Cubierta**, **Cubierta parcialmente (brecha)**, **No aplica** o **Supuesto declarado**. No certifican conformidad normativa ni ejecución del producto.

## 5.1 Visión general del proyecto

**Estado: Cubierta parcialmente (brecha).**
ProCertify responde a una licitación para llevar la certificación profesional a una plataforma web, desde la inscripción hasta la emisión y verificación del certificado.
El plan integra dos incrementos, cuatro hitos y 36 historias de usuario, con restricciones de seguridad, accesibilidad y rendimiento.
La propuesta tiene costo y plazo calculados. La confirmación del calendario y de la disponibilidad y el seguimiento de la exposición de la beta son condiciones de la oferta.
Detalle: [[01-Extension-Modelo-Verbal]], [[04b-Declaracion-Alcance]], [[06a-Intro-Estimacion]] y [[08b-Contrato]].

### 5.1.1 Resumen del proyecto

**Estado: Cubierta parcialmente (brecha).**
El sistema atenderá a candidatos, administradores, organismos de certificación, instituciones educativas y empresas verificadoras.
Se planifican 27 RF en la beta y nueve RF adicionales para la versión final, sobre una arquitectura definida para los diez módulos funcionales desde el primer incremento.
El desarrollo suma 3352 horas-persona; la aceptación de la oferta exige revisar la viabilidad de la beta, cuya probabilidad aproximada de cumplir el plazo es 50 %.
Detalle: [[02b-Actores]], [[04c-Modelo-Ciclo-Vida]] y [[06a-Intro-Estimacion]].

#### 5.1.1.1 Propósito, alcance y objetivos

**Estado: Cubierta.**
La finalidad es ofrecer certificaciones virtuales confiables y verificables, reducir barreras de acceso y permitir el recaudo por certificaciones y materiales de estudio.
El alcance reúne 36 RF y 18 RNF en diez módulos funcionales, más MOD-00 para obligaciones transversales; se apoya en ocho necesidades de negocio y las necesidades de los interesados.
Incluye examen adaptativo, IA externa, antifraude, certificados con QR, material, apelaciones y pagos; excluye aplicaciones nativas, exámenes físicos, contenido académico propio y pasarela propia.
Detalle: [[01-Extension-Modelo-Verbal]], [[02c-Necesidades-Negocio]], [[02d-Necesidades-Interesados]] y [[04b-Declaracion-Alcance]].

#### 5.1.1.2 Supuestos y restricciones

**Estado: Supuesto declarado.**
Se exige microservicios con Java y Python, React y SQL, con beta al tercer mes y final al sexto; IA, antifraude, pasarela, 2FA y correo se adquieren a terceros.
La capacidad convencional es 4 × 6 × 160 = 3840 horas-persona; 10 h/PF es una hipótesis de productividad, no una medición del equipo.
El calendario usa cinco días por semana sin festivos; deben confirmarse disponibilidad de personas y cliente, cotizaciones, supuestos FPA y tratamiento tributario antes del compromiso.
Detalle: [[04b-Declaracion-Alcance]], [[02e-Requisitos-Interfaz]], [[06a-Intro-Estimacion]] y [[06b-Presupuesto-Curva-S]].

#### 5.1.1.3 Entregables del proyecto

**Estado: Cubierta.**
La EDT contiene cuatro ramas y 16 paquetes: gestión y habilitación, beta, versión final y cierre; cada paquete se vincula con requisitos y criterios de terminado.
M1 reúne línea base y acuerdos beta; M2, infraestructura, arquitectura y diseño; M3, componentes, integración, informe de pruebas y beta validada; M4, ampliaciones, regresión, documentación y cierre.
El producto se entrega como plataforma web desplegada, versiones de código e informes digitales, con manuales por perfil y traspaso de cuentas; el acta final es única y corresponde a EDT 4.2.
Detalle: [[04b-Declaracion-Alcance]] y [[08b-Contrato]], Anexo 1.

#### 5.1.1.4 Resumen de cronograma y presupuesto

**Estado: Cubierta.**
El calendario nominal va del 11-ene-2027 al 9-jul-2027, en 26 semanas: M1 22-ene, M2 5-feb, M3 9-abr y M4 9-jul.
C = COP 206.120.000; Rc = COP 12.181.000; línea base C + Rc = COP 218.301.000; Rg = COP 21.830.100; presupuesto total = COP 240.131.100.
El personal por rama EDT suma COP 14.500.000 en gestión y habilitación, COP 100.050.000 en beta, COP 61.900.000 en versión final y COP 15.100.000 en cierre. El cuadro de 06b añade COP 14.570.000 de otros costos y APIs a ese subtotal de personal.
El honorario del 10 % sobre el presupuesto total (COP 24.013.110) lleva el precio calculado a COP 264.144.210: dos pagos de COP 52.828.842 y dos de COP 79.243.263, exigibles con aceptación definitiva. El contrato establece el precio, los pagos y el tope de APIs.
Detalle: [[06a-Intro-Estimacion]], [[06b-Presupuesto-Curva-S]] y [[08b-Contrato]], cláusulas 4 y 5.

### 5.1.2 Evolución del plan

**Estado: Cubierta.**
La v1.0 integra la Entrega 1; esta v2.0 incorpora la medición de calidad y mejora continua de la Entrega 2 sobre la misma página de destino, conservando el historial.
Durante el proyecto, la revisión semanal y las compuertas M1–M4 podrán producir actualizaciones justificadas de alcance, fechas, recursos y costos.
Los cambios conservarán su motivo y aprobación en issues y versiones; los compromisos contractuales se ajustarán por escrito con el cliente. La actualización del 14-dic-2026 incorpora los ajustes de la revisión cruzada del equipo.
Detalle: [[03a-Mapa-Procesos-Caracterizacion]], [[06a-Intro-Estimacion]] y [[08b-Contrato]], cláusula 12; plan de revisión cruzada en [[Home]].

## 5.2 Referencias

**Estado: Cubierta parcialmente (brecha).**
La estructura sigue la cláusula 5 según la tabla de contenido pública de ISO/IEC/IEEE 16326:2009, consultada el 11-dic-2026.
El tailoring usa ISO/IEC/IEEE 12207:2017 y el White Paper CMMI de 2006 del curso; estimación y contrato se apoyan en Sesión 06 y las diapositivas de acuerdos indicadas en sus páginas.

> Fuente: ISO/IEC/IEEE 12207:2017(E), *Systems and software engineering — Software life cycle processes*, texto oficial en inglés con traducciones del equipo al español. Cláusulas 6.1.1 (pp. 24–26), 6.1.2 (pp. 27–28), 6.3.1 (pp. 38–40), 6.3.2 (pp. 40–43), 6.3.4 (pp. 44–46), 6.3.8 (pp. 53–55), 6.4.8 (pp. 79–82), 6.4.9 (pp. 82–85) y 6.4.11 (pp. 89–92).

Las rúbricas E1 y E2 (Paso 6, §2.4 y §2.6) y los requisitos definen el alcance de esta consolidación. Para calidad se usan el modelo ISO/IEC 25010:2011 y los catálogos ISO/IEC 25023:2016 (producto) e ISO/IEC 25022:2016 (uso), según las fichas y los códigos declarados en [[E2-01a-Seleccion-Caracteristicas]] y [[E2-02a-Calidad-En-Uso]]. E2-03b/c/d aporta GQM y KPI; E2-04a el PDCA simulado; E2-05a las prácticas continuas.
Detalle: [[05a-Intro-Gestion-Riesgos]], [[06a-Intro-Estimacion]], [[07a-Aplicacion-Normativa]], [[07c-Proceso-Integracion]], [[07d-Proceso-Verificacion]], [[07e-Proceso-Adquisicion]], [[E2-01a-Seleccion-Caracteristicas]], [[E2-02a-Calidad-En-Uso]], [[E2-03b-KPI-Integracion]], [[E2-03c-KPI-Verificacion]], [[E2-03d-KPI-Adquisicion]], [[E2-04a-Ciclo-PDCA]] y [[E2-05a-Practicas-Mejora-Continua]].

## 5.3 Definiciones

**Estado: Cubierta.**
CAR-01–CAR-04 identifica características de producto; MED-01–MED-08, sus medidas. GQM relaciona objetivo, preguntas y métricas; KPI mide desempeño del proceso; PDCA significa Planificar, Hacer, Verificar y Actuar. DRE es eficacia de eliminación de defectos y complementa KPI-VER-2. CAR de CMMI significa análisis y resolución de causas y se distingue de los issues de características `[CAR]`.
RF identifica un requisito funcional expresado como HU; RNF, una obligación de calidad con métrica y umbral; RI, una interfaz; RSG, un riesgo; ACT, una actividad; M1–M4, hitos.
EDT descompone entregables; FPA mide tamaño funcional en PF; PERT estima duración y dispersión; CPM identifica holguras y ruta crítica; VME sustenta la contingencia monetaria.
C es costo estimado, Rc contingencia y Rg reserva de gestión. Una HU resuelta en beta cumple los criterios verificables en ese incremento; los diferidos del Anexo 1 C siguen obligatorios en M4. Verificar requisitos y validar uso son decisiones distintas.
Detalle: [[06a-Intro-Estimacion]], [[06b-Presupuesto-Curva-S]] y [[08b-Contrato]], cláusula 1.

## 5.4 Contexto del proyecto

**Estado: Cubierta.**
La Entrega 1 prepara la propuesta de una consultora. La rúbrica E2 sitúa la revisión de calidad en un escenario de licitación ganada e inicio de ejecución; esa premisa académica no acredita adjudicación real ni construcción del sistema. El docente representa al cliente.
El equipo de cuatro personas adapta 15 procesos de ciclo de vida a una plataforma de microservicios dependiente de seis interfaces externas.
El marco incluye organización, infraestructura, aceptación, métodos y mejora continua. Esta v2.0 planifica medición y respuesta a desviaciones; los resultados del PDCA son simulados.
Detalle: [[03a-Mapa-Procesos-Caracterizacion]], [[04c-Modelo-Ciclo-Vida]] y [[08b-Contrato]].

### 5.4.1 Modelo de procesos

**Estado: Cubierta.**
El ciclo incremental tiene dos entregas y siete procesos clave: requisitos, arquitectura, diseño, implementación, integración, verificación y validación.
La arquitectura se define una sola vez para los diez módulos en el primer incremento; el segundo reutiliza esa base e incorpora material, apelaciones y pagos.
El mapa completa 15 procesos con cuatro estratégicos y cuatro de apoyo. Integración y verificación se repiten por incremento, con adquisición e infraestructura como entradas explícitas.
Detalle: [[03a-Mapa-Procesos-Caracterizacion]], [[04c-Modelo-Ciclo-Vida]] y [[07a-Aplicacion-Normativa]].

### 5.4.2 Plan de mejora de procesos

**Estado: Cubierta.**
La mejora se gobierna con los nueve KPI de integración, verificación y adquisición: una alerta abre análisis, acción con responsable/plazo y comprobación; los problemas persistentes o críticos se abordan mediante PDCA. Las tres prácticas permanentes son CI con pruebas de integración contra la especificación de la interfaz y regresión (técnica, 6.4.8), revisión por pares de código y casos RNF (técnica, 6.4.9) y revisión quincenal de proveedores con retrospectiva basada en KPI (gestión, 6.1.1). Danna, Samuel Gutierrez y Samuel Andrade coordinan respectivamente esos procesos; Juan Pablo incorpora las decisiones al PMP.
El ciclo simulado se dispara al validar la beta en ACT-12 (semana 13): KPI-VER-2 = 8/(32+8) = 20 %, superior a la alerta >15 %, con un escape crítico. Ishikawa y cinco porqués proponen una causa controlable: revisión general sin cobertura mínima por categoría ni aprobación registrada por lote, apoyada en automatización y mocks insuficientes. El 15 % es un umbral de gestión; sin serie histórica no se afirma variación estadística especial.
Planificar prepara lista, revisión independiente y CI realista; Hacer pilota MOD-03 en semanas 14–19; Verificar compara el 20 % inicial con 1/(11+1) = 8,3 %, meta ≤10 % y cero críticos. La cohorte piloto es independiente y no se suma otra vez al cierre integral. KPI-VER-1 = 22/22 = 100 % y KPI-VER-3 = 3/24 h = 12,5 % respaldan el resultado simulado, sin demostrar causalidad.
Actuar formaliza en 07d y en este PMP la lista de seis categorías, la compuerta previa por lote y CI escalonada (5.4.4 y 5.8.9). La lista v1.1 añade vista previa de multimedia cerca de 100 MB, comprobación de que una confirmación repetida genera un solo cobro y una sola dispersión, conciliación de pagos y confidencialidad de apelaciones. Al cerrar ACT-22 se confirma el desempeño en los diez módulos; si los escapes superan 15 % o aparece un crítico, se propone PDCA #2 sobre reglas financieras/legales y regresión de extremo a extremo. Todo el ciclo y sus 30 h adicionales son simulados; su ejecución requiere control de cambios (5.6.2).
Detalle: [[E2-03b-KPI-Integracion]], [[E2-03c-KPI-Verificacion]], [[E2-03d-KPI-Adquisicion]], [[E2-04a-Ciclo-PDCA]] y [[E2-05a-Practicas-Mejora-Continua]].

### 5.4.3 Plan de infraestructura

**Estado: Cubierta.**
ACT-04 habilita nube, CI y pruebas beta en semana 3; ACT-15 prepara el entorno final y datos de regresión en semana 14. La infraestructura tiene 40 horas-persona asignadas.
Se requieren SQL, repositorios, GitHub Actions, respaldos, monitoreo y dispositivos con cámara para Chromium, Firefox y Safari; las credenciales se gestionarán como secretos.
El presupuesto separa nube de desarrollo/beta e Incremento 2, observabilidad, dominio y entorno de garantía. Los equipos y herramientas ordinarias están incluidos en tarifas supuestas; el aprovisionamiento aún no ha ocurrido.
Detalle: [[03a-Mapa-Procesos-Caracterizacion]], [[06a-Intro-Estimacion]], [[06b-Presupuesto-Curva-S]] y [[07c-Proceso-Integracion]].

### 5.4.4 Métodos, herramientas y técnicas

**Estado: Cubierta.**
La solución empleará microservicios Java/Python, React y SQL, con contratos de interfaz y pruebas automatizadas en integración continua. Se incorporan la revisión de accesibilidad WCAG 2.1 nivel AA, las pruebas automatizadas con Selenium en Chromium, Firefox y Safari y los mocks con latencia de 200–600 ms, errores y microcortes. El chequeo rápido de Chromium/accesibilidad corre en cada PR (objetivo ~5 min); la matriz completa y red degradada, en develop y de noche. Esta ampliación surge del piloto y Actuar, sin atribuirla a la beta v1.0.
FPA cuenta 64 funciones dentro de una única frontera; PERT y CPM separan días de duración de horas-persona; la curva S representa costo acumulado planificado.
Wiki, issues, Milestones y Roadmap del Project #22 conservarán la trazabilidad. El libro de estimación conserva las votaciones y el consenso de Planning Poker.
Detalle: [[06a-Intro-Estimacion]], [[06b-Presupuesto-Curva-S]], [[07c-Proceso-Integracion]], [[E2-04a-Ciclo-PDCA]] y [[E2-05a-Practicas-Mejora-Continua]].

### 5.4.5 Plan de aceptación del producto

**Estado: Cubierta.**
El proveedor verificará y el cliente validará con usuarios selectos. M3 exige al menos 26 de 36 HU resueltas en beta, de las 27 planificadas, y una cuenta operativa de cada uno de los cinco tipos de usuario.
Los criterios dependientes de MOD-09/MOD-10 de ocho HU se difieren expresamente a M4; las apelaciones beta tendrán revisión manual acordada y los pagos llegarán en el segundo incremento.
M4 exige 36/36 HU y los RNF aplicables. Las mediciones de RNF-07, RNF-08 y RNF-09 en M3 son diagnósticas y sus umbrales se aplican en M4. Las ocho MED informan la verificación y las tres medidas en uso informan la validación; sus metas no sustituyen criterios contractuales ni autorizan aceptación automática. Los RNF no seleccionados en el catálogo siguen obligatorios. El contrato fija revisión de cinco días hábiles colombianos para M1/M2 y diez para M3/M4, correcciones y actas; el silencio no significa aceptación y la condicional no causa pago.
Detalle: [[02b-Actores]], [[04b-Declaracion-Alcance]], [[08b-Contrato]], cláusulas 7, 8 y 11 y Anexo 1, [[E2-01a-Seleccion-Caracteristicas]] y [[E2-02a-Calidad-En-Uso]].

### 5.4.6 Organización del proyecto

**Estado: Cubierta.**
Cuatro integrantes comparten ejecución, con responsables de entregables y procesos; un rol no supone contratar una persona adicional.
Juan Pablo consolida PMP y estimación; Samuel Gutierrez coordina cronograma, presupuesto y verificación; Danna lidera integración y contrato; Samuel Andrade lidera riesgos y coordina adquisición.
El cliente decide aceptación y cambios contractuales; proveedores responden por sus servicios. La rotación de revisión evita que un artefacto quede bajo control exclusivo de su autor.
Detalle: [[06a-Intro-Estimacion]], [[07c-Proceso-Integracion]], [[07d-Proceso-Verificacion]] y [[07e-Proceso-Adquisicion]]; [[Home]] (revisión cruzada).

#### 5.4.6.1 Interfaces externas

**Estado: Cubierta.**
El cliente aporta usuarios selectos, contenidos y decisiones de aceptación; el proveedor comunica entregas, riesgos y cambios por los mecanismos del contrato.
Los proveedores de RI-01 a RI-05 tienen interlocución comercial y técnica para acuerdos, sandboxes, incidentes, límites y traspaso de cuentas. RI-06 corresponde al dispositivo y navegador del usuario.
Los cinco actores de la plataforma se diferencian de estos proveedores; las condiciones de servicio externo no reemplazan la responsabilidad del equipo ante el cliente.
Detalle: [[02b-Actores]], [[02e-Requisitos-Interfaz]], [[07e-Proceso-Adquisicion]] y [[08b-Contrato]].

#### 5.4.6.2 Interfaces internas

**Estado: Cubierta.**
La coordinación se apoya en entregables con entradas y salidas: adquisición e infraestructura habilitan integración; la configuración integrada pasa a verificación y después a validación.
Danna coordina el ensamblaje, Samuel Gutierrez organiza la verificación, Samuel Andrade coordina proveedores y Juan Pablo alinea cambios con la planificación.
El 14-dic-2026 el equipo hizo la revisión cruzada en GitHub con un revisor distinto del autor. La rotación y la evidencia se describen en la sección de revisión cruzada de 5.10.
Detalle: [[03a-Mapa-Procesos-Caracterizacion]], [[07c-Proceso-Integracion]], [[07d-Proceso-Verificacion]] y [[07e-Proceso-Adquisicion]].

#### 5.4.6.3 Autoridades y responsabilidades

**Estado: Cubierta.**
El responsable de cada ACT coordina su cierre; las horas se reparten por persona en el cronograma y no se atribuyen todas al coordinador.
El responsable del riesgo mantiene su análisis y propone tratamiento; evaluación y control gestiona repercusiones de costo, plazo y consumo de reservas.
El cliente aprueba aceptación y cambios por escrito; los representantes firmarán modificaciones contractuales. Juan Pablo consolidó el PMP y Samuel Andrade revisó la consolidación el 14-dic-2026.
Detalle: [[05a-Intro-Gestion-Riesgos]], [[06a-Intro-Estimacion]] y [[08b-Contrato]], cláusulas 12–14.

## 5.5 Planificación del proyecto

**Estado: Cubierta parcialmente (brecha).**
El trabajo se descompone en 16 paquetes EDT y 24 ACT con predecesoras, PERT, CPM, responsables y asignaciones por persona.
La propuesta relaciona 3352 horas de desarrollo, hitos y costos en lugar de estimar documentos aislados; la garantía posterior está provisionada aparte.
La capacidad, la productividad y el calendario son supuestos de la oferta por confirmar. La definición del programa de capacitación figura como brecha en B-06.
Detalle: [[04b-Declaracion-Alcance]], [[06a-Intro-Estimacion]] y [[06b-Presupuesto-Curva-S]].

### 5.5.1 Iniciación del proyecto

**Estado: Cubierta parcialmente (brecha).**
ACT-01 consolida la línea base de gestión y requisitos; ACT-02 prepara los acuerdos de servicios necesarios para la beta desde las primeras dos semanas.
La oferta incluye estimación, equipo, servicios e infraestructura, pero no demuestra activación contractual ni disponibilidad ya comprometida por los cuatro integrantes.
La iniciación requiere validar supuestos de estimación y formación antes de aprobar compromisos; 12207 6.3.1.3 c) queda diferida a la adjudicación.
Detalle: [[06a-Intro-Estimacion]], [[07e-Proceso-Adquisicion]] y [[08b-Contrato]].

#### 5.5.1.1 Plan de estimación

**Estado: Cubierta.**
El FPA obtiene 295 PF sin ajustar, TDI 49, VAF 1,14 y 336,30 PF ajustados; a 10 h/PF da 3363 horas. La FPA reparte el esfuerzo por proporción de puntos de función (2.280 h en el Incremento 1 y 1.083 h en el Incremento 2), mientras que el cronograma asigna 1.920 h hasta la beta y 1.432 h después por el mayor trabajo de integración, verificación y cierre del Incremento 2. La diferencia total de 11 h (0,3 %) se cubre con la contingencia de `#75 [RSG-05]`.
A 12 h/PF se requieren 4035,60 horas y se supera la capacidad de 3840: deben validarse productividad y agrupaciones lógicas, incluidos los cinco EIF supuestos.
El 13 de diciembre de 2026 los cuatro integrantes votaron las 36 HU y acordaron sus puntos de consenso y supuestos. Solo RF-02 y RF-05 requirieron una segunda votación. El total fue de 570 puntos: 476 (83,5 %) para el Incremento 1 (beta) y 94 (16,5 %) para el Incremento 2. MOD-04 y MOD-05 concentran el 46,0 % de los puntos frente al 15,3 % de los PF sin ajustar. Las horas de referencia provienen de la FPA. Se reestimará ante cambios aprobados y hallazgos del diseño/beta.
Detalle: [[06a-Intro-Estimacion]] y hoja `estimacion-FPA-PlanningPoker.xlsx`.

#### 5.5.1.2 Plan de personal

**Estado: Supuesto declarado.**
La planificación considera cuatro personas, cada una con techo convencional de 960 horas de desarrollo, sin asumir dedicación exclusiva ya contratada.
Samuel Andrade tiene 780 h; Juan Pablo, 860 h; Danna, 862 h; Samuel Gutierrez, 850 h: total 3352 h, con comprobación de máximos de ocho horas diarias y 40 semanales.
La disponibilidad debe confirmarse antes de comprometer la oferta. La garantía reserva otras 32 horas por integrante después del cierre, dentro de una provisión de 128 h separada del desarrollo.
Detalle: [[06a-Intro-Estimacion]], cronograma PERT/CPM y [[06b-Presupuesto-Curva-S]].

#### 5.5.1.3 Plan de adquisición de recursos

**Estado: Supuesto declarado.**
ACT-02 dispone de 40 h para acuerdos y sandboxes de IA, antifraude, 2FA y correo; ACT-14 dispone de otras 40 h para pasarela, del 12 al 23 de abril de 2027.
ACT-04/15 habilitan los entornos antes de integración. Se compararán alternativas y se acordarán costos, protección de datos, servicio y aceptación técnica; no se supone compra adicional de hardware.
El consumo base de APIs es COP 2.880.000 y el tope con contingencia de RSG-10 es COP 3.267.000. La selección, cotización y contratación reales siguen siendo actividades por ejecutar.
Detalle: [[06b-Presupuesto-Curva-S]], [[07e-Proceso-Adquisicion]] y [[08b-Contrato]], cláusulas 6 y 10.

#### 5.5.1.4 Plan de capacitación del personal

**Estado: Cubierta parcialmente (brecha).**
El tailoring reconoce que la experiencia y reutilización necesarias para sostener 10 h/PF deben confirmarse; 06a deja formación como necesidad si el equipo no puede justificarlas.
La rotación de revisión y documentación atiende RSG-14, pero no constituye por sí sola un programa de capacitación técnica.
Faltan necesidades por persona, contenidos, fechas y criterios de salida; se definirán antes de aprobar la oferta si la revisión de competencias revela brechas, recalculando horas y costo cuando corresponda.
Detalle: [[06a-Intro-Estimacion]] y [[05a-Intro-Gestion-Riesgos]].

### 5.5.2 Planes de trabajo del proyecto

**Estado: Cubierta parcialmente (brecha).**
La EDT se traduce en 24 actividades y cuatro hitos, con 1920 horas hasta beta y 1432 después, sin duplicar esfuerzo FPA y ACT.
La integración depende de componentes, nube y servicios disponibles; la verificación y validación tienen ventanas propias. ACT-21 protege M4 con diez días y cero horas comprometidas automáticamente.
El desglose es reproducible, aunque las fechas necesitan calendario colombiano y la beta sigue expuesta a 50 % de probabilidad aproximada; esas condiciones requieren revisión antes del compromiso.
Detalle: [[04b-Declaracion-Alcance]], [[06a-Intro-Estimacion]] y [[06b-Presupuesto-Curva-S]].

#### 5.5.2.1 Actividades de trabajo

**Estado: Cubierta.**
Los 16 paquetes EDT cubren gestión/habilitación, beta, final y cierre; las 24 ACT descomponen su preparación, construcción, integración, pruebas y aceptación.
La arquitectura abarca los diez módulos; las construcciones de beta se organizan en cuatro frentes paralelos y las del segundo incremento en material, soporte/apelaciones y pagos.
Cada ACT conserva código EDT, predecesoras y criterio de trabajo; ACT-23 prepara documentación y ACT-24 formaliza el cierre. La reserva ACT-21 representa protección de plazo y no trabajo adicional ficticio.
Detalle: [[04b-Declaracion-Alcance]] y [[06a-Intro-Estimacion]], cronograma y actividades ACT-01–ACT-24.

#### 5.5.2.2 Asignación de cronograma

**Estado: Supuesto declarado.**
La ruta crítica protegida es ACT-01→03→05→08→10→11→12→13→18→19→20→21→22→24, con 130 días hábiles nominales, diez de reserva final.
La beta tiene media de 65 días, desviación estándar de 3,6056 días y plazo de 65 días. Su probabilidad de cumplir M3 es del 50 %. El cierre tiene media de trabajo de 120 días, plazo de 130 días y probabilidad del 97,38 % con la reserva consumible. La probabilidad se calcula con la media y la desviación estándar PERT de la ruta crítica, como en el ejemplo de clase (Gestión de Riesgos, diap. 42).
Son aproximaciones de ruta, no de toda la red. El calendario nominal no descuenta festivos y supone disponibilidad del equipo y del cliente. M1/M2 se controlan por su vencimiento aunque una actividad tenga holgura global. El cronograma se presenta en la vista Roadmap del Project #22.
Se programa preparación del piloto en semanas 14–15, revisión de MOD-03 el 7 de mayo, verificación del 12 al 17 y validación el 20–21 de mayo; el Actuar simulado se formaliza después del 21 de mayo y antes de ACT-20. Las revisiones RNF de MOD-09/MOD-10 se programan antes de esa compuerta. El calendario único de proveedores se recoge en 5.6.6.
Detalle: [[06a-Intro-Estimacion]] (cronograma y viabilidad de la beta) y [[E2-04a-Ciclo-PDCA]].

#### 5.5.2.3 Asignación de recursos

**Estado: Cubierta parcialmente (brecha).**
Los paquetes distribuyen 3352 h entre cuatro personas y roles de gestión, arquitectura, construcción/integración, pruebas, infraestructura y cierre.
Integración suma 480 h; el rol de verificación y validación suma 800 h. La carga por persona se comprueba diariamente y por semana, sin confundir coordinación con ejecución individual.
El techo convencional deja 488 h de desarrollo sin asignar, pero la beta usa las 1920 h convencionales de tres meses; ese saldo semestral no demuestra capacidad disponible en cualquier actividad ni elimina precedencias.
Para el piloto simulado se propone Samuel Andrade (26 h nuevas), con capacidad libre en semanas 16–19; Danna valida después de terminar ACT-17 (4 h nuevas). Samuel Gutierrez está ocupado 8 h/día en ACT-18 y no ejecuta ni firma ese piloto. Las 120 h de Juan Pablo en ACT-16 se redistribuyen en 100 h de construcción/diseño, 16 h de corrección inicial y 4 h de corrección del escape; la preparación usa horas existentes de ACT-13/15. Las 30 h nuevas requieren aprobación para ejecutar el piloto y se tramitan por control de cambios.
Detalle: [[06a-Intro-Estimacion]], cronograma PERT/CPM, [[06b-Presupuesto-Curva-S]] y [[E2-04a-Ciclo-PDCA]].

#### 5.5.2.4 Asignación de presupuesto

**Estado: Cubierta parcialmente (brecha).**
El costo se distribuye por actividad y rol; las tarifas integran equipos, herramientas y administración ordinaria y se complementan con nube, APIs, respaldos, dominio y garantía.
C = COP 206.120.000 incluye 128 h de garantía posterior; Rc = COP 12.181.000 monetiza 15 amenazas sin sumar oportunidades. La línea base es COP 218.301.000 y Rg suma COP 21.830.100. Para la oferta, el equipo adoptó como supuestos las probabilidades Baja = 10 %, Media = 30 % y Alta = 60 %, la reserva de gestión del 10 % de la línea base y el honorario del 10 % sobre el presupuesto total.
La necesidad simulada de 30 h del piloto requiere valorar tarifas por rol, impacto en costo y fuente autorizada de financiación antes de ejecutarse. No se incorpora automáticamente al total de 3352 h, a C/Rc/Rg, a la curva S ni al precio contractual.
La curva S semanal acumula la línea base y mantiene aparte el techo total de COP 240.131.100. Las tarifas internas son supuestos declarados. Las cotizaciones y el tratamiento tributario se confirmarán antes de firmar.
Detalle: [[06b-Presupuesto-Curva-S]], libro de presupuesto y curva S.

## 5.6 Evaluación y control del proyecto

**Estado: Cubierta parcialmente (brecha).**
La revisión semanal comparará avance aceptado, fechas, costos y riesgos frente a la línea base; M1–M4 sirven como compuertas contractuales.
Las desviaciones producirán acciones con responsable y comprobación, manteniendo el plan anterior y aprobando los cambios que afecten compromisos.
El control integra medidas de producto y uso, nueve KPI de proceso y respuesta mediante prácticas/PDCA (5.6.5 y 5.8.7). Los supuestos de plazo se confirman antes del compromiso y los cambios de esfuerzo requieren aprobación. Los resultados del piloto son simulados.
Detalle: [[03a-Mapa-Procesos-Caracterizacion]], [[06a-Intro-Estimacion]], [[06b-Presupuesto-Curva-S]] y [[08b-Contrato]].

### 5.6.1 Plan de gestión de requisitos

**Estado: Cubierta.**
La línea base identifica 36 RF, 18 RNF y seis RI; los requisitos se relacionan con módulos, necesidades y pruebas de aceptación.
Los RF tienen HU y criterios; los RNF conservan métricas y umbrales. La verificación entregará matriz hasta componente y prueba; el cambio de requisitos requiere evaluar alcance, horas, costo, fechas y riesgo.
Los RNF se trazan a CAR/MED o a pruebas dedicadas; RNF-07/08/09 se interpretan como calidad en uso y RNF-11 como portabilidad/adaptabilidad, conservando sus obligaciones originales. MED-06 registra una necesidad implícita de firma de servidor, sin convertirla unilateralmente en un nuevo RNF contractual.
Los proveedores externos se documentan como interfaces y no como actores adicionales. La ambigüedad entre documentos se resolverá con la prelación y el control de cambios del contrato, sin interpretación unilateral.
Detalle: [[02b-Actores]], [[02c-Necesidades-Negocio]], [[02d-Necesidades-Interesados]], [[02e-Requisitos-Interfaz]] y [[08b-Contrato]], cláusulas 1, 3, 7 y 12.

### 5.6.2 Plan de control de cambios de alcance

**Estado: Cubierta parcialmente (brecha).**
RSG-11 trata las adiciones informales como una amenaza a plazo y presupuesto; cualquier solicitud se registrará antes de modificar la línea base.
El equipo distinguirá defecto frente a requisito vigente de funcionalidad nueva y estimará impactos sobre EDT, actividades, costo y aceptación.
Los cambios contractuales necesitan acuerdo escrito; si no se aprueban, permanece el compromiso anterior. Las correcciones obligatorias no se renombrarán como cambios para reducir los 36 RF del cierre.
**Cambio sujeto a aprobación — piloto PDCA simulado.** Se debe registrar la necesidad adicional de 30 h, repartida en 26 h de Samuel Andrade (24 de verificación y 2 de clasificación/validación) y 4 h de validación de Danna. Juan Pablo consolida la solicitud con alcance, carga diaria, tarifas por rol, costo, financiación y efectos en hitos; Samuel Gutierrez verifica red/capacidad/presupuesto y los responsables técnicos sustentan el piloto. La capacidad libre y la holgura no financian trabajo. Antes de ejecutar, el equipo debe resolver la aprobación interna y obtener acuerdo escrito del cliente si cambia un compromiso contractual; mientras tanto se conserva la línea base fuente de 3352 h y el presupuesto vigente.
Detalle: [[04b-Declaracion-Alcance]], [[05a-Intro-Gestion-Riesgos]], [[E2-04a-Ciclo-PDCA]] y [[08b-Contrato]], cláusula 12.

### 5.6.3 Plan de control del cronograma

**Estado: Cubierta parcialmente (brecha).**
Se revisarán semanalmente avance aceptado, dependencias, vencimientos y holguras; las actividades de integración y pruebas críticas requieren corrección oportuna de bloqueos.
La beta conserva su exposición de 50 %: no se demostró un colchón de cuatro días con los paquetes disponibles sin romper dependencias o superar capacidad. La reserva de ACT-21 se ubica después de M3.
Antes del compromiso se deben confirmar el calendario y la participación del cliente. Una desviación activa reasignación viable y cambio acordado; la contingencia monetaria no garantiza recuperar días. Los KPI de preparación, resolución de incidentes y retrabajo anticipan bloqueos de ACT-10/11/19/20; la incorporación real del piloto y sus 30 h requiere comprobar carga y actualizar dependencias solo mediante cambio aprobado.
Detalle: [[06a-Intro-Estimacion]] (viabilidad de la beta), [[06b-Presupuesto-Curva-S]] y [[07c-Proceso-Integracion]].

### 5.6.4 Plan de control del presupuesto

**Estado: Cubierta parcialmente (brecha).**
El seguimiento semanal comparará horas y costo real con curva S y avance aceptado; gastar más no significa completar más trabajo.
El consumo de contingencia tendrá riesgo y decisión asociados; Rg permanece separada de la línea base. El contrato de precio fijo distingue costos internos del precio cobrado al cliente.
KPI-ADQ-3 contrasta gasto real con presupuesto acumulado al mismo corte (meta ≤100 %, alerta >110 % o proyección sobre presupuesto más contingencia); no se confunde con el tope contractual total. Las 30 h simuladas del piloto se presupuestarán solo tras decisión de cambio.
Las APIs tienen alerta al 80 % del tope de COP 3.267.000 y bloqueo de nuevo consumo de pago adicional al 100 %, con ampliación por cambio aprobado y asignación contractual del exceso.
Detalle: [[06b-Presupuesto-Curva-S]], [[07e-Proceso-Adquisicion]] y [[08b-Contrato]], cláusulas 5, 6 y 12.

### 5.6.5 Plan de aseguramiento de la calidad

**Estado: Cubierta.**
El control de calidad compara los entregables con los RF/RNF, las ocho MED de producto y las tres medidas de uso en el hito correspondiente; el tablero de nueve KPI permite detectar fallas de preparación, escape de defectos, retrabajo y desempeño de proveedores. La matriz de 5.8.7 resume responsables, momentos y criterios; las fichas E2 conservan GQM, fórmula, escala y datos operativos.
Samuel Gutierrez consolida verificación; Danna integración y Samuel Andrade adquisición. Una alerta genera una acción trazable, y KPI-VER-2 activa análisis causal según 5.4.2. No se acepta avance sin evidencia ni se cambia un umbral para presentar cumplimiento; producto, uso y proceso se leen en conjunto para evitar mejoras aparentes por recortar pruebas.
Se cierra la brecha documental de integración de E2. La revisión objetiva del cumplimiento y el seguimiento de las no conformidades se documentan según 5.8.6. Las mediciones y la mejora simulada no acreditan cumplimiento real ni causan pagos.
Detalle: [[E2-01a-Seleccion-Caracteristicas]], [[E2-02a-Calidad-En-Uso]], [[E2-03b-KPI-Integracion]], [[E2-03c-KPI-Verificacion]], [[E2-03d-KPI-Adquisicion]] y [[E2-04a-Ciclo-PDCA]].

### 5.6.6 Planes de gestión de subcontratistas

**Estado: Cubierta.**
La adquisición cubre cinco servicios externos, con evaluación técnica, acuerdos, sandboxes y seguimiento del desempeño; RI-06 se excluye de contratación porque es cámara/navegador.
Samuel Andrade coordina proveedores, Danna acepta técnicamente sandboxes y Samuel Gutierrez concilia consumo. Los acuerdos beta se requieren en M1; RI-03 se verifica al cierre de ACT-14, el 23-abr-2027, antes de ACT-19.
El calendario único fija cortes ordinarios los viernes de semanas 2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22, 24 y 26, y extraordinarios en semana 13 (beta) y 25 (validación final). En 45 min se revisan proveedores (30) y los nueve KPI en retrospectiva (15), acordando 1–3 acciones con responsable/fecha. Los cortes extraordinarios conservan los acumulados. ADQ-2 cuenta cada incidencia una sola vez, según el corte en que vence su plazo. Semana 26 concilia consumo hasta M4 y traspasa acuerdos. Se mantiene control semanal de habilitación e intervención en menos de 48 h hábiles ante bloqueantes.
Se prevén revisiones quincenales, alternativas para IA y antifraude, tratamiento de incumplimientos y traspaso de cuentas en M4. La dependencia externa no exonera automáticamente al proveedor principal.
Detalle: [[07e-Proceso-Adquisicion]], [[08b-Contrato]], cláusulas 6 y 10, [[E2-03d-KPI-Adquisicion]] y [[E2-05a-Practicas-Mejora-Continua]].

### 5.6.7 Plan de cierre del proyecto

**Estado: Cubierta.**
ACT-23 prepara documentación técnica y manuales; ACT-22 valida el producto y ACT-24 formaliza la única aceptación final y cierre en semana 26.
El cierre exige 36/36 HU, informes de RF/RNF, código y versiones, cuentas externas, licencias, lecciones aprendidas y acta con defectos menores y comienzo de garantía.
La garantía de 90 días calendario tiene provisión propia y continúa después del desarrollo. Antes de M4 el proveedor demuestra la capacidad de cumplir RNF-03 y RNF-04 con monitoreo desde la beta y simulacros de recuperación. En garantía el cliente opera la plataforma y el proveedor corrige los defectos del software conforme al contrato. Los pagos y derechos se rigen por las condiciones contractuales.
Detalle: [[04b-Declaracion-Alcance]] y [[08b-Contrato]], Anexo 1 y cláusulas 6, 15 y 18.

## 5.7 Entrega del producto

**Estado: Cubierta.**
La entrega será digital: versiones integradas etiquetadas, despliegue web, contratos de interfaz, informes y documentación, sin instaladores ni medios físicos.
Las configuraciones beta-rc y final-rc pasarán de integración a verificación; luego el cliente validará beta y final antes de formalizar aceptación.
M4 incluye manual por tipo de usuario, guía de despliegue/operación, documentación de módulos y traspaso de servicios externos. La entrega nominal, la aceptación definitiva y el pago tienen condiciones diferentes.
Detalle: [[07c-Proceso-Integracion]], [[04b-Declaracion-Alcance]] y [[08b-Contrato]], cláusulas 5–7 y Anexo 1.

## 5.8 Planes de procesos de apoyo

**Estado: Cubierta parcialmente (brecha).**
Configuración, información, riesgos, supervisión, revisión y pruebas sostienen los dos incrementos mediante responsables, registros y compuertas.
El mapa adapta estos procesos al equipo de cuatro personas: no se crean departamentos ni auditorías independientes ficticias.
La v2.0 integra la medición y mejora de E2, documenta la revisión cruzada y declara en B-04 la brecha de revisión con el texto íntegro de la norma. Los controles formalizados por Actuar se distinguen de la revisión general de v1.0.
Detalle: [[03a-Mapa-Procesos-Caracterizacion]], [[05a-Intro-Gestion-Riesgos]] y [[07a-Aplicacion-Normativa]].

### 5.8.1 Supervisión del proyecto y entorno de trabajo

**Estado: Cubierta.**
El equipo coordinará trabajo y riesgos en seguimiento semanal; durante las ventanas de integración se prevé control diario de resultados y bloqueos.
Issues, responsables, hitos y revisión por pares permitirán distribuir tareas y atender ausencias asociadas a RSG-14, respetando el límite de carga por persona.
La infraestructura común, los entornos de pruebas y las versiones revisadas sostendrán el trabajo compartido. Los desacuerdos con cliente o proveedores se escalarán por las vías del contrato.
Detalle: [[06a-Intro-Estimacion]], [[07c-Proceso-Integracion]], [[07d-Proceso-Verificacion]] y [[08b-Contrato]], cláusula 13.

### 5.8.2 Gestión de decisiones

**Estado: Cubierta.**
Las decisiones se adaptan a reuniones y registros del equipo, sin seleccionar un proceso organizacional separado; cada decisión relevante conservará motivo e impacto en issues o wiki.
Las alternativas de SDK y componentes se compararán frente a RNF, costo y plazo; las decisiones de tratamiento de riesgo se coordinarán con evaluación y control.
La autoridad técnica no sustituye al cliente para aceptar entregas o alterar alcance. La selección de procesos críticos distingue los tres ejes y evita presentar adquisición como actividad de ruta crítica.
Detalle: [[03a-Mapa-Procesos-Caracterizacion]], [[07a-Aplicacion-Normativa]], [[07e-Proceso-Adquisicion]] y [[08b-Contrato]].

### 5.8.3 Gestión de riesgos

**Estado: Cubierta.**
El perfil reúne 17 riesgos publicados como issues #66 a #82: 15 amenazas y dos oportunidades; las amenazas se distribuyen en siete altas y ocho medias, sin amenazas bajas iniciales.
Cada riesgo tiene responsable, probabilidad, impacto, respuesta y disparador; los altos se revisarán semanalmente, los medios cada quince días y el perfil completo al inicio de cada incremento.
El seguimiento usará conteos por banda y VME residual, sin sumar puntajes ordinales P×I. Rc = COP 12.181.000 corresponde a las amenazas monetizadas; las oportunidades se llevan aparte.
Detalle: [[05a-Intro-Gestion-Riesgos]], registro RSG-01–RSG-17 y [[06b-Presupuesto-Curva-S]].

### 5.8.4 Gestión de la configuración

**Estado: Cubierta.**
El control abarca código, wiki, requisitos, contratos de interfaz, libros y manifiestos, preservando versiones y línea base aprobada de cada incremento.
La integración prevé revisiones por pares y pruebas antes de fusionar, con etiquetas beta-rc y final-rc y trazabilidad hasta ACT, módulos, RF/RNF e interfaces.
Todo cambio de alcance o análisis de riesgo conservará justificación; antes de entregar se comprobará correspondencia entre versión, pruebas y compromisos. El historial del PMP distingue v1.0 de esta actualización v2.0. Se versionan el inventario de interfaces, protocolos, matriz de casos, lista RF/RNF v1.1, resultados y decisiones de cambio. La evidencia de la revisión cruzada del 14-dic-2026 se detalla en 5.10.
Detalle: [[03a-Mapa-Procesos-Caracterizacion]], [[07c-Proceso-Integracion]] y [[08b-Contrato]], cláusula 12.

### 5.8.5 Gestión de la información

**Estado: Cubierta.**
La información narrativa se conservará en wiki; requisitos, riesgos y actividades, en issues; el cronograma, en Roadmap; estimaciones y costos, en libros e informes referenciados.
Los resultados de integración/verificación incluirán versión, entorno y anomalías; los datos biométricos tendrán acceso restringido, registros de acceso y condiciones de retención y borrado previstas contractualmente.
CAR/MED se conservarán en issues padre–hijo del Project #22 (vista Plan de Medición agrupada por padre, sin huérfanos); las medidas en uso, KPI, PDCA y prácticas, en la wiki. Cada registro de medición conservará corte, versión, entorno, fuente, numerador/denominador, responsable y condición real o simulada, con evidencia protegida cuando contenga datos sensibles.
Las credenciales no se publicarán en los artefactos; el cierre transferirá documentación y acceso al cliente. Esta adaptación usa configuración y contrato, sin crear un proceso documental adicional separado.
Detalle: [[03a-Mapa-Procesos-Caracterizacion]], [[07c-Proceso-Integracion]], [[07d-Proceso-Verificacion]] y [[08b-Contrato]], cláusulas 16 y 17.

### 5.8.6 Aseguramiento de la calidad

**Estado: Cubierta.**
Como proceso de apoyo, 6.3.8 revisará objetivamente que artefactos y prácticas cumplan planes, normas y rúbrica, y seguirá las no conformidades hasta cierre; 5.6.5 usa esos resultados para controlar el proyecto.
La independencia se adapta a revisión por un integrante distinto del autor y controles automáticos; no existe un equipo SQA externo. El plan asigna revisores y define la evidencia de cada artefacto.
Se completa el vínculo documental con medición/mejora de E2: 6.3.8 auditará listas, aprobación previa por lote, integridad de evidencias, conteos de defectos y horas de retrabajo. La revisión por pares del 14-dic-2026 se documenta en GitHub como se describe en 5.10.
Detalle: [[03a-Mapa-Procesos-Caracterizacion]], [[07c-Proceso-Integracion]] y [[07d-Proceso-Verificacion]]; [[Home]] (revisión cruzada).

### 5.8.7 Medición

**Estado: Cubierta.**
El plan conserva FPA, horas, PERT/CPM, costos, reservas y curva S e integra tres niveles de calidad: atributos de producto (25023), resultados de usuarios en contexto (25022) y desempeño del proceso (KPI). Las metas son criterios planificados, no resultados reales. El detalle GQM y las definiciones operativas se conservan en las fichas enlazadas; este resumen fija qué controla el PMP.

**Producto — cuatro CAR y ocho MED.** Cada responsable lidera la recolección y su par revisa evidencia: CAR-01 Samuel Andrade/Danna; CAR-02 Juan Pablo/Samuel Andrade; CAR-03 Samuel Gutierrez/Juan Pablo; CAR-04 Danna/Samuel Gutierrez. Las medidas de producto usan escala de razón y no sustituyen la validación con actores. Las MED se verifican en ACT-11 (semanas 11–12) y ACT-20 (21–22), con las particularidades temporales indicadas.

| CAR | MED y código ISO/IEC 25023:2016 | Criterio y fuente resumidos |
|---|---|---|
| CAR-01 Eficiencia de desempeño | MED-01 `PTb-1-G`, tiempo medio con antifraude | Media y p95 < 2 s, y sobrecarga media ≤ 300 ms (`#23 [RNF-01]`, `#63 [RNF-16]`). Corridas emparejadas con y sin antifraude por escenario y tipo de operación. La aceptación exige cero casos con total ≥ 2 s o sobrecarga > 300 ms, con máximos y excedencias registrados por separado en cargas iniciales y transiciones. Primera recolección en semanas 10–12. |
| CAR-01 | MED-02 `PCa-2-G`, capacidad concurrente | En M3 se prueba el volumen acordado en el Plan de Beta. En M4 se sostienen ≥ 500 usuarios concurrentes en cada una de cinco repeticiones de 30 min, con 80 % en examen y 20 % en consultas, p95 ≤ 2 s y 5xx < 1 % (`#24 [RNF-02]`). |
| CAR-02 Fiabilidad | MED-03 `RAv-1-G`, disponibilidad | ≥99,9 % mensual, sin mantenimiento programado (#25). El proveedor configura el monitoreo y mide desde la beta hasta M4. En operación el cliente continúa el seguimiento mensual. Una ventana corta solo acredita el periodo observado. |
| CAR-02 | MED-04 `RRe-1-G`, MTTR | MTTR < 43 minutos por incidente (`#26 [RNF-04]`), con registro del máximo individual. En meses sin incidentes se informa «No aplica». El proveedor realiza simulacros en semanas 12 y 21–22, antes de M4. El cliente registra los incidentes durante la operación. MED-03 y MTBF ≥1000 h se comprueban con sus propios registros. |
| CAR-03 Seguridad | MED-05 `SCo-1-G`, protección de ítems confidenciales | X=1−A/B=1: ningún ítem confidencial expuesto sin autorización (#64), más auditoría de accesos; pruebas de permisos/bitácoras. |
| CAR-03 | MED-06 `SNo-1-G`, firma digital de eventos | 100 % de los eventos críticos con firma digital del servidor verificable y fecha registrada, y 100 % de las alteraciones simuladas detectadas. La medida respalda la integridad y el vínculo con la sesión 2FA y se registra como necesidad `origen:implicita`. |
| CAR-04 Usabilidad | MED-07 `UAc-1-G`, funciones utilizables por personas con discapacidad | 100 % de funciones utilizables, con comprobaciones de WCAG 2.1 nivel AA y texto en alertas (#32); comprobaciones automáticas y manuales. |
| CAR-04 | MED-08 `UOp-1-G`, consistencia operativa | 100 % de diez variantes con controles y mensajes coherentes entre QR y código, recorrido de ≤ 3 clics y sin pasos administrativos (`#43 [RNF-13]`). Las pruebas de `#41 [RF-18]` y `#44 [RNF-14]` verifican aparte los campos autorizados y el rechazo de códigos inválidos. |

Detalle: [[E2-01a-Seleccion-Caracteristicas]] y los issues CAR-01–04/MED-01–08 del plan de medición. Siete medidas tienen `origen:rnf`; MED-06 es implícita. La selección no elimina adecuación funcional, compatibilidad, mantenibilidad ni portabilidad: los RF y los RNF restantes siguen bajo pruebas dedicadas (TLS, 2FA, integridad de códigos, MTBF, autoguardado ≤5 s, archivos <100 MB, complejidad y navegadores).

**Calidad en uso — tres medidas, tres escenarios.** Danna coordina protocolos y evidencia con los actores; el cliente valida en ACT-12 (semana 13) y ACT-22 (semana 25; aceptación final y cierre en ACT-24, semana 26). Efectividad y eficiencia tienen escala de razón; SUS es intervalo, no porcentaje.

| Escenario / actor | Medida ISO/IEC 25022:2016 y cálculo | Umbral | Producto que influye |
|---|---|---|---|
| ESC-01 candidato presenta examen con cámara, antifraude y red >20 Mbps | `Ef-1-G`: sesiones que completan examen y resultado / sesiones iniciadas ×100; observación y bitácora | >80 % (#30) | CAR-01/02/04 |
| ESC-02 empresa verifica autenticidad/vigencia por código o QR | `Ey-1-G`: promedio de segundos desde pantalla de verificación hasta confirmación; observación y telemetría, con p95 | ≤30 s promedio; ninguna exitosa >45 s | CAR-01/04/03 |
| ESC-03 organismo crea certificación y publica examen sin formación en programación | `SUs-1-G`: media de SUS, diez ítems invertidos/ajustados y multiplicados por 2,5 | ≥80 puntos (#29) | CAR-04/01/02 |

En M3 se usan estas mediciones como diagnóstico. Para M4, el cliente designa al menos un Usuario Selecto por cada uno de los cinco perfiles. Se aplican tareas principales por perfil, se exige > 80 % de éxito global y se reporta el resultado de cada perfil. Tras las tareas se promedian los cuestionarios SUS completos (≥ 80 puntos) y se registra cuántos respondieron por perfil. La encuesta de `#31 [RNF-09]` mantiene su criterio de ≥ 85 % de calificaciones de 4 o 5 estrellas en cada perfil tras una hora. Detalle: [[E2-02a-Calidad-En-Uso]] y [[08b-Contrato]], cláusula 8.3 y Anexo 1, sección B.

**Proceso — nueve KPI.** Todos tienen escala de razón (% salvo INT-3 en horas hábiles). Los denominadores nulos se reportan N/A, conservando conteos y motivo; no se confunden con cumplimiento. Se usa inventario fijo de 15 interfaces en Inc. 1 y 23 acumuladas en Inc. 2 para INT-1.

| KPI / control | Meta | Alerta | Fuente, momento y responsable |
|---|---|---|---|
| INT-1: interfaces listas / planificadas ×100 | 100 % (15/15 y 23/23) | <90 % una semana antes, o RI crítica sin contrato/mock revisado | Inventario, PR y CI; semanal en implementación y compuerta ACT-10/19; Danna. |
| INT-2: corridas fallidas / válidas ×100 | ≤10 % | >20 % semanal o ≥3 fallos seguidos de una interfaz en integración | CI clasificada por causa; semanal desde semana 3, diario ACT-10/19; Danna. |
| INT-3: suma de tiempos fallo→verde / incidentes resueltos | ≤4 h hábiles | >8 h promedio semanal o incidente >12 h en ACT-10/19 | Tiempos CI/issues; semanal desde semana 5 y diario en integración; Danna. |
| VER-1: casos revisados por par y ejecutados con evidencia / planificados ×100 | ≥95 % total y 100 % críticos | <90 % al día 8 o <100 % en RNF seguridad/antifraude | Matriz, revisión y reportes; preparación semanal, cortes día 5 y cierre día 10 ACT-11/20; Samuel Gutierrez. |
| VER-2: D_val / (D_ver+D_val) ×100 | ≤10 %, cero críticos | >15 % o cualquier crítico | Issues válidos por fase/severidad; cierre ACT-12/22 y cohorte piloto; Samuel Gutierrez y Danna; piloto Samuel Andrade y Danna. |
| VER-3: horas de retrabajo por reapertura/regresión / horas de verificación ×100 | ≤15 % | >25 %. En ACT-11 se escala de inmediato, se verifica la capacidad de reasignación y se replanifica según RSG-05 y M3. En ACT-20 se evalúa el uso autorizado de la reserva de M4 según plazo, horas y presupuesto. | Horas e historial de issues; día 5/cierre ACT-11/20; Samuel Gutierrez; piloto Samuel Andrade. |
| ADQ-1: servicios acordados y habilitados a tiempo / planificados ×100 | 100 % (4/4 beta, 1/1 pasarela) | Alerta preventiva con <75 % al día 7 de ACT-02 o sin avance formal al día 5 de ACT-14. Acción inmediata si ACT-02 o ACT-14 vence con <100 % y escalamiento adicional al cliente o la coordinación si el atraso llega a ≥3 días hábiles. | Acuerdos y sandboxes, seguimiento semanal en ACT-02 y ACT-14 y control de vigencia en cada corte. Responsable: Samuel Andrade. |
| ADQ-2: IDs de la cohorte cerrados dentro de plazo / IDs únicos cuyo plazo vence en el corte ×100 | ≥90 % y 100 % bloqueantes | <80 % en el corte o bloqueante >2 días hábiles en ACT-10/11/19/20. Se vigilan los bloqueantes entre cortes. | Issues de proveedores y cierre técnico según el calendario de 5.6.6. Plazo desde la apertura: 2 días hábiles para bloqueantes y 5 para las demás. Responsable: Samuel Andrade. |
| ADQ-3: gasto API real acumulado / presupuestado al mismo corte ×100 | ≤100 % | >110 % o proyección >presupuesto más contingencia RSG-10 | Consolas y hoja Semanal de 06b, sin Rc en denominador; calendario 5.6.6; Samuel Andrade con conciliación de Samuel Gutierrez. |

Detalle: [[E2-03b-KPI-Integracion]], [[E2-03c-KPI-Verificacion]] y [[E2-03d-KPI-Adquisicion]]. La lectura semanal y la retrospectiva de 5.6.6 cruzan los nueve indicadores: no se desactivan pruebas para bajar fallos/gasto, no se inflan defectos triviales ni se reclasifican escapes sin doble firma; las recurrencias conservan ID y horas. La severidad se presenta en conteos por categoría, sin promediar escalas ordinales. Los KPI sirven para mejorar procesos, sin penalizar personas.
El piloto simulado conserva cohorte y ventanas propias: 22 casos, verificación 12–17 de mayo, validación 20–21 de mayo, 11 defectos en verificación y uno en validación; sus 12 IDs no se suman nuevamente al corte integral. Sus 24 h de verificación incluyen 4,5 h de revisión, 16,5 de ejecución normal y 3 de retrabajo (1 de corrección y 2 de re-verificación), de modo que VER-3=12,5 %. Los conteos integrales requieren doble firma Samuel Gutierrez/Danna; el piloto, Samuel Andrade/Danna. Los valores 20 %→8,3 % pertenecen exclusivamente a la simulación de [[E2-04a-Ciclo-PDCA]], no a una línea base observada.

### 5.8.8 Revisiones y auditorías

**Estado: Cubierta parcialmente (brecha).**
La revisión cruzada del 14-dic-2026 asignó a cada artefacto un revisor distinto de su autor. El alcance y los registros se describen en 5.10. Tras el Actuar simulado se programan revisiones RNF de MOD-09 y MOD-10 (4–5 h estimadas por módulo) antes de ACT-20, con auditoría de 6.3.8 y verificación de cierre en ACT-22.
Durante el desarrollo se prevén revisiones técnicas de interfaces y casos, comprobación de configuración y compuertas M1–M4; las observaciones tendrán criterio, evidencia y seguimiento.
Las auditorías las realiza el equipo. El umbral de M3 y la identificación del Project se documentan en `B-09`.
Detalle: [[07c-Proceso-Integracion]], [[07d-Proceso-Verificacion]], [[08b-Contrato]] y [[Home]] (revisión cruzada).

### 5.8.9 Verificación y validación

**Estado: Cubierta parcialmente (brecha).**
ACT-11/20 verificarán requisitos y regresión sobre versiones integradas; ACT-12/22 validarán con interesados. Se contemplan pruebas funcionales, carga, seguridad, accesibilidad, navegadores y desconexión.
Verificación revisa evidencia frente a RF/RNF; validación comprueba aptitud de uso con los cinco perfiles. Los criterios diferidos de ocho HU se completarán en M4 y no se borrarán por haber aceptado la beta.
El enfoque incorpora las ocho MED de producto y las tres medidas de uso de 5.8.7. El refinamiento de Actuar se formaliza como planificación v2.0 tras el piloto simulado; no se presenta como ejecutado en el sistema real.
**Cambio en 07d v1.0→v2.0:** se conserva la revisión por pares general y se añaden lista obligatoria y aprobación previa por lote. La lista cubre seis categorías: (1) nominales con criterios Dado/Cuando/Entonces; (2) bordes/red y tamaño de archivos; (3) concurrencia, sobrecarga antifraude y mocks con latencia/fallos; (4) seguridad, permisos y auditoría; (5) WCAG 2.1 nivel AA; (6) Chromium/Firefox/Safari/móvil. La versión v1.1 suma multimedia permitida cerca de 100 MB y escenarios de confirmación repetida con un solo cobro y una sola dispersión, conciliación en pagos y confidencialidad de apelaciones. Los casos se diseñan durante implementación y se completa cobertura después del piloto, antes de ACT-20.
**Compuerta:** ningún lote RNF entra a ACT-20 sin aprobación registrada de un par distinto al autor del módulo. La salida exige evidencia de pruebas y corrida verde de accesibilidad en PR y pruebas con Selenium en Chromium, Firefox y Safari, con mocks que simulan fallos en develop/nocturna. Se auditan VER-1/2/3; ACT-22 comprueba sostenimiento en el alcance integral y decide si requiere otro PDCA. `07d` especifica este control.
Detalle: [[07d-Proceso-Verificacion]], [[04c-Modelo-Ciclo-Vida]], [[08b-Contrato]], Anexo 1, [[E2-03c-KPI-Verificacion]] y [[E2-04a-Ciclo-PDCA]].

## 5.9 Planes adicionales

**Estado: Cubierta.**
El dominio exige protección de imágenes y registros antifraude, consentimiento, acceso confidencial, tratamiento de falsos positivos y medidas de accesibilidad frente a gestos solicitados.
El contrato integra estas obligaciones, límites reales del control de pestaña, contingencia manual de apelaciones durante beta y garantía posterior de 90 días con 128 horas provisionadas.
No se requiere entrega en medios físicos ni compra de una pasarela propia; la operación productiva posterior se transfiere al cliente. Estas exclusiones no eliminan seguridad, documentación, transición ni garantía.
Detalle: [[02e-Requisitos-Interfaz]], [[05a-Intro-Gestion-Riesgos]], [[07e-Proceso-Adquisicion]] y [[08b-Contrato]], cláusulas 9, 11 y 16–18.

## 5.10 Material final (anexos/índice)

**Estado: Cubierta.**
El soporte de este PMP reúne EDT, libros FPA/Poker, cronograma PERT/CPM y presupuesto con curva S; los resúmenes permiten reconstruir las cifras sin sumar estimaciones duplicadas.
El Anexo 1 del contrato conserva aceptación por entregable, RNF y criterios diferidos; el Anexo 2 relaciona riesgos con respuestas contractuales. Los comentarios en issues y los commits de revisión de la wiki documentan la revisión cruzada del 14-dic-2026.
Se agregan como soporte E2-01a, cuatro CAR y ocho MED, E2-02a, E2-03b/c/d, E2-04a con Ishikawa y E2-05a. La tabla registra el cierre documental de B-01, el mecanismo de revisión y las brechas de la v2.0.
Detalle: [[04b-Declaracion-Alcance]], [[06a-Intro-Estimacion]], [[06b-Presupuesto-Curva-S]], [[08b-Contrato]], [[E2-01a-Seleccion-Caracteristicas]], [[E2-02a-Calidad-En-Uso]], [[E2-03b-KPI-Integracion]], [[E2-03c-KPI-Verificacion]], [[E2-03d-KPI-Adquisicion]], [[E2-04a-Ciclo-PDCA]] y [[E2-05a-Practicas-Mejora-Continua]].

### Brechas, supuestos y plan de cierre

Los responsables y momentos siguientes organizan el cierre propuesto; no constituyen evidencia de que ya se ejecutó. Las filas se reflejan en los estados de sus cláusulas y, por agregación, en sus secciones superiores.

| ID | Cláusulas afectadas | Brecha o condición | Responsable de cierre | Momento y evidencia necesaria |
|---|---|---|---|---|
| B-01 | 5.4.2; 5.6.5; 5.8.6; 5.8.7; 5.8.9 | **Cerrada documentalmente en v2.0:** integradas 4 CAR/8 MED, 3 medidas de uso, 9 KPI, PDCA/Actuar y 3 prácticas. B-07 registra la revisión cruzada. | Juan Pablo consolida; responsables de E2 aportan; Samuel Andrade revisa. | Soporte: resúmenes y enlaces de estas cláusulas; revisión cruzada en B-07, revisión de la norma en B-04 y 30 h en B-10. |
| B-02 | 5.1.1.2; 5.5.1.1; 5.5.1.2; 5.6.3 | La productividad de 10 h/PF y los supuestos del conteo FPA requieren contraste durante la ejecución. | Juan Pablo y Samuel Gutierrez. | Contrastar los supuestos de diseño y la productividad al ejecutar el proyecto. Reestimar ante cambios aprobados. |
| B-03 | 5.1.1.2; 5.5.2.2; 5.6.3 | Festivos no modelados; fechas nominales no equivalen a plazos contractuales de revisión/corrección en días hábiles colombianos. | Samuel Gutierrez, con revisión de Juan Pablo y acuerdo del cliente. | Antes del compromiso de ejecución: validar calendario y disponibilidad, registrar efecto en hitos, dependencias y contrato; conservar la base nominal mientras no exista cambio aprobado. |
| B-04 | 5.2; 5.8.8; 5.8.9 | **Brecha declarada:** el PMP se estructuró con la tabla de contenido pública de ISO/IEC/IEEE 16326:2009, cláusula 5. La cobertura se limita a la estructura publicada. | Líderes de tailoring y revisores. | Cerrar la brecha revisando el PMP con el texto íntegro de la edición 2009. |
| B-05 | 5.1; 5.1.1; 5.5.2.2; 5.6.3 | Beta con 50 % de probabilidad aproximada por ruta dominante; no se demostró colchón antes de M3. | Samuel Gutierrez y Juan Pablo, con equipo y cliente. | Antes de aprobar oferta: revisar estimaciones y entregas parciales con evidencia de carga/predecesoras; acordar respuesta RSG-05. No reducir O/M/P, omitir HU ni usar la reserva de M4 como protección de M3. |
| B-06 | 5.5.1.4 | No hay programa detallado de capacitación; la tasa depende de competencias y reutilización por confirmar. | Equipo, coordinado con Juan Pablo. | Antes de aprobar capacidad: comprobar competencias y, si hay faltantes, definir personas, formación, calendario y criterio de salida, ajustando esfuerzo/costo. |
| B-07 | 5.8.6; 5.8.8; preliminares | **Revisión cruzada del 14-dic-2026** en GitHub. | Los cuatro integrantes según la rotación de revisión. Samuel Andrade revisó el PMP. | Comentarios de los revisores en los issues revisados y commits de revisión en la wiki, según el detalle de 5.10. |
| B-08 | 5.1.1.2; 5.5.1.3; 5.5.2.4; 5.6.4 | **Supuestos declarados de la oferta:** tarifas internas, unidades y costos de APIs, proveedor e impuestos. | Responsables de presupuesto, adquisición y contrato. | Confirmar cotizaciones, condiciones y tratamiento tributario antes de firmar. Conciliar 06b y contrato si cambia el precio. |
| B-09 | 5.8.8 | **Cerrada:** [[06a-Intro-Estimacion]] registra 27 HU planificadas para M3. La cláusula 8.1.a de [[08b-Contrato]] fija la aceptación en al menos 26 de las 36 HU. | Autores y revisores de estimación, presupuesto y cronograma. | El Anexo 1, sección C, de [[08b-Contrato]] lista los criterios diferidos. [[06b-Presupuesto-Curva-S]] documenta el presupuesto y el Roadmap del Project #22 («PMP — grupo-27»). |
| B-10 | 5.5.2.2–5.5.2.4; 5.6.2–5.6.4; 5.8.8 | **Cambio sujeto a aprobación:** si se ejecuta el piloto, se deben autorizar las 30 h simuladas (26 Samuel Andrade + 4 Danna), con asignación y financiación. La actualización documental de 07d ya recoge los controles del piloto. | Juan Pablo consolida; Samuel Gutierrez contrasta capacidad y costo; líderes técnicos y autoridad correspondiente deciden. | Antes de ejecutar: registrar solicitud con tarifas, costo, carga diaria, financiación y efectos; aprobar y actualizar artefactos afectados si procede. Las 4–5 h por módulo de revisión final también deben encajar en la carga comprobada, sin usar holgura como financiación. |

### Evidencia de revisión cruzada

El 14 de diciembre de 2026, Danna (@pdanna632) revisó a Samuel Andrade (@saandrader19), Samuel Andrade a Juan Pablo (@jangelz-unal), Juan Pablo a Samuel Gutierrez (@sgutierrezbe) y Samuel Gutierrez a Danna. Juan Pablo consolidó el PMP y Samuel Andrade revisó esa consolidación.
La evidencia de la revisión cruzada se documenta en GitHub mediante los comentarios de los revisores en los issues revisados de módulos (MOD), riesgos (RSG), actividades (ACT) de la ruta crítica, características de calidad (CAR) y medidas de producto (MED), y mediante los commits de revisión hechos por los revisores en la wiki. El historial del PMP permite comparar v1.0 y v2.0.

**Límite de aplicación:** no se marca ninguna cláusula completa como «No aplica»: todas tienen pertinencia al proyecto, aunque algunas se adapten a servicios web y al equipo académico. La ausencia de medios físicos, hardware por comprar o alta gerencia independiente es una adaptación puntual, no una razón para omitir entrega, recursos, calidad o control.
