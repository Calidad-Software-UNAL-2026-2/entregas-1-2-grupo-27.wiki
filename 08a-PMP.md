# Paso 8.2 — Plan de Gestión del Proyecto (PMP) de ProCertify

## Historial de revisiones

| Versión | Fecha de entrega prevista | Entrega | Consolida | Descripción |
|---|---|---|---|---|
| v1.0 | 2026-12-14 | Entrega 1 | @jangelz-unal | Versión inicial consolidada de la Entrega 1 |

**Identificación:** ProCertify, grupo 27, Calidad de Software, Universidad Nacional de Colombia, sede Medellín, período 2026-2. Responsable de consolidación: Juan Pablo Angel. Revisor: Samuel Andrade (@saandrader19).

**Versión v1.0.** Plan de Gestión del Proyecto para la Entrega 1 del 14 de diciembre de 2026. El contrato se presenta como propuesta académica.

El índice sigue la numeración y los títulos en español de la cláusula 5 de ISO/IEC/IEEE 16326:2009 según el índice iTeh/SIST. El cotejo contra el texto íntegro de esa edición figura entre las brechas. Los estados expresan cobertura documental de la planificación: **Cubierta**, **Cubierta parcialmente (brecha)**, **No aplica** o **Supuesto declarado**. No certifican conformidad normativa ni ejecución del producto.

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
La v1.0 integra la Entrega 1; la v2.0 incorporará medición de calidad y mejora continua de la Entrega 2 sobre la misma página, conservando el historial.
Durante el proyecto, la revisión semanal y las compuertas M1–M4 podrán producir actualizaciones justificadas de alcance, fechas, recursos y costos.
Los cambios conservarán su motivo y aprobación en issues y versiones; los compromisos contractuales se ajustarán por escrito con el cliente. La revisión por pares precede al cierre de cada versión académica.
Detalle: [[03a-Mapa-Procesos-Caracterizacion]], [[06a-Intro-Estimacion]] y [[08b-Contrato]], cláusula 12; plan de revisión cruzada en [[Home]].

## 5.2 Referencias

**Estado: Cubierta parcialmente (brecha).**
La estructura sigue la cláusula 5 de ISO/IEC/IEEE 16326:2009 según la ficha de ISO y el índice iTeh/SIST consultados el 11-dic-2026.
El tailoring usa ISO/IEC/IEEE 12207:2017 y el White Paper CMMI de 2006 del curso; estimación y contrato se apoyan en Sesión 06 y las diapositivas de acuerdos indicadas en sus páginas.

> Fuente: ISO/IEC/IEEE 12207:2017(E), *Systems and software engineering — Software life cycle processes*, texto oficial en inglés; las traducciones al español son del equipo. (6.1.1, pp. 24–26; 6.3.1, pp. 38–40; 6.4.8, pp. 79–82; 6.4.9, pp. 82–85).

La rúbrica E1 y los requisitos definen el alcance de esta consolidación.
Detalle: [[05a-Intro-Gestion-Riesgos]], [[06a-Intro-Estimacion]], [[07a-Aplicacion-Normativa]], [[07c-Proceso-Integracion]], [[07d-Proceso-Verificacion]] y [[07e-Proceso-Adquisicion]].

## 5.3 Definiciones

**Estado: Cubierta.**
RF identifica un requisito funcional expresado como HU; RNF, una obligación de calidad con métrica y umbral; RI, una interfaz; RSG, un riesgo; ACT, una actividad; M1–M4, hitos.
EDT descompone entregables; FPA mide tamaño funcional en PF; PERT estima duración y dispersión; CPM identifica holguras y ruta crítica; VME sustenta la contingencia monetaria.
C es costo estimado, Rc contingencia y Rg reserva de gestión. Una HU resuelta en beta cumple los criterios verificables en ese incremento; los diferidos del Anexo 1 C siguen obligatorios en M4. Verificar requisitos y validar uso son decisiones distintas.
Detalle: [[06a-Intro-Estimacion]], [[06b-Presupuesto-Curva-S]] y [[08b-Contrato]], cláusula 1.

## 5.4 Contexto del proyecto

**Estado: Cubierta parcialmente (brecha).**
La Entrega 1 presenta la propuesta de una consultora en el escenario de licitación. El docente representa al cliente en el escenario académico.
El equipo de cuatro personas adapta 15 procesos de ciclo de vida a una plataforma de microservicios dependiente de seis interfaces externas.
El marco incluye organización, infraestructura, aceptación y métodos; la mejora continua queda parcialmente cubierta hasta integrar la Entrega 2 en v2.0.
Detalle: [[03a-Mapa-Procesos-Caracterizacion]], [[04c-Modelo-Ciclo-Vida]] y [[08b-Contrato]].

### 5.4.1 Modelo de procesos

**Estado: Cubierta.**
El ciclo incremental tiene dos entregas y siete procesos clave: requisitos, arquitectura, diseño, implementación, integración, verificación y validación.
La arquitectura se define una sola vez para los diez módulos en el primer incremento; el segundo reutiliza esa base e incorpora material, apelaciones y pagos.
El mapa completa 15 procesos con cuatro estratégicos y cuatro de apoyo. Integración y verificación se repiten por incremento, con adquisición e infraestructura como entradas explícitas.
Detalle: [[03a-Mapa-Procesos-Caracterizacion]], [[04c-Modelo-Ciclo-Vida]] y [[07a-Aplicacion-Normativa]].

### 5.4.2 Plan de mejora de procesos

**Estado: Cubierta parcialmente (brecha).**
Las revisiones cruzadas, el registro de anomalías y las acciones correctivas permiten detectar problemas de los procesos desde la Entrega 1.
Se priorizan integración, verificación y adquisición por requisitos de calidad, riesgos y ruta crítica; adquisición se justifica por exposición a proveedores, aunque tenga cero horas en ruta crítica.
Los objetivos, KPI y el ciclo de mejora se integran en la v2.0 de la Entrega 2. Los escenarios de mejora son simulados.
Detalle: [[07a-Aplicacion-Normativa]], [[07c-Proceso-Integracion]], [[07d-Proceso-Verificacion]] y [[07e-Proceso-Adquisicion]].

### 5.4.3 Plan de infraestructura

**Estado: Cubierta.**
ACT-04 habilita nube, CI y pruebas beta en semana 3; ACT-15 prepara el entorno final y datos de regresión en semana 14. La infraestructura tiene 40 horas-persona asignadas.
Se requieren SQL, repositorios, GitHub Actions, respaldos, monitoreo y dispositivos con cámara para Chromium, Firefox y Safari; las credenciales se gestionarán como secretos.
El presupuesto separa nube de desarrollo/beta e Incremento 2, observabilidad, dominio y entorno de garantía. Los equipos y herramientas ordinarias están incluidos en tarifas supuestas; el aprovisionamiento aún no ha ocurrido.
Detalle: [[03a-Mapa-Procesos-Caracterizacion]], [[06a-Intro-Estimacion]], [[06b-Presupuesto-Curva-S]] y [[07c-Proceso-Integracion]].

### 5.4.4 Métodos, herramientas y técnicas

**Estado: Cubierta.**
La solución empleará microservicios Java/Python, React y SQL, con contratos de interfaz y pruebas automatizadas en integración continua.
FPA cuenta 64 funciones dentro de una única frontera; PERT y CPM separan días de duración de horas-persona; la curva S representa costo acumulado planificado.
Wiki, issues, Milestones y Roadmap del Project #22 conservarán la trazabilidad. El libro de estimación conserva las votaciones y el consenso de Planning Poker.
Detalle: [[06a-Intro-Estimacion]], [[06b-Presupuesto-Curva-S]] y [[07c-Proceso-Integracion]].

### 5.4.5 Plan de aceptación del producto

**Estado: Cubierta.**
El proveedor verificará y el cliente validará con usuarios selectos. M3 exige al menos 26 de 36 HU resueltas en beta, de las 27 planificadas, y una cuenta operativa de cada uno de los cinco tipos de usuario.
Los criterios dependientes de MOD-09/MOD-10 de ocho HU se difieren expresamente a M4; las apelaciones beta tendrán revisión manual acordada y los pagos llegarán en el segundo incremento.
M4 exige 36/36 HU y los RNF aplicables. El contrato fija revisión de cinco días hábiles colombianos para M1/M2 y diez para M3/M4, correcciones y actas; el silencio no significa aceptación y la condicional no causa pago.
Detalle: [[02b-Actores]], [[04b-Declaracion-Alcance]] y [[08b-Contrato]], cláusulas 7, 8 y 11 y Anexo 1.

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
En la revisión académica, Danna revisa a Samuel Andrade; Samuel Andrade, a Juan Pablo; Juan Pablo, a Samuel Gutierrez; y Samuel Gutierrez, a Danna. Esta rotación permite conocer el trabajo de otro integrante y contrastar las interfaces entre artefactos.
Detalle: [[03a-Mapa-Procesos-Caracterizacion]], [[07c-Proceso-Integracion]], [[07d-Proceso-Verificacion]] y [[07e-Proceso-Adquisicion]]; matriz local de revisión cruzada.

#### 5.4.6.3 Autoridades y responsabilidades

**Estado: Cubierta.**
El responsable de cada ACT coordina su cierre; las horas se reparten por persona en el cronograma y no se atribuyen todas al coordinador.
El responsable del riesgo mantiene su análisis y propone tratamiento; evaluación y control gestiona repercusiones de costo, plazo y consumo de reservas.
El cliente aprueba aceptación y cambios por escrito; los representantes firmarán modificaciones contractuales. Juan Pablo consolida el PMP y Samuel Andrade revisa esa consolidación, sin declarar la revisión ya realizada.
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
El FPA obtiene 295 PF sin ajustar, TDI 49, VAF 1,14 y 336,30 PF ajustados; a 10 h/PF da 3363 horas. Las ACT asignan 3352 h, 11 h menos que FPA. El equipo acordó cubrir las 11 h (0,3 %) con la reserva de contingencia asociada a RSG-05 (estimaciones optimistas).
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
Detalle: [[06a-Intro-Estimacion]] (cronograma y viabilidad de la beta).

#### 5.5.2.3 Asignación de recursos

**Estado: Cubierta.**
Los paquetes distribuyen 3352 h entre cuatro personas y roles de gestión, arquitectura, construcción/integración, pruebas, infraestructura y cierre.
Integración suma 480 h; el rol de verificación y validación suma 800 h. La carga por persona se comprueba diariamente y por semana, sin confundir coordinación con ejecución individual.
El techo convencional deja 488 h de desarrollo sin asignar, pero la beta usa las 1920 h convencionales de tres meses; ese saldo semestral no demuestra capacidad disponible en cualquier actividad ni elimina precedencias.
Detalle: [[06a-Intro-Estimacion]], cronograma PERT/CPM y [[06b-Presupuesto-Curva-S]].

#### 5.5.2.4 Asignación de presupuesto

**Estado: Supuesto declarado.**
El costo se distribuye por actividad y rol; las tarifas integran equipos, herramientas y administración ordinaria y se complementan con nube, APIs, respaldos, dominio y garantía.
C = COP 206.120.000 incluye 128 h de garantía posterior; Rc = COP 12.181.000 monetiza 15 amenazas sin sumar oportunidades. La línea base es COP 218.301.000 y Rg suma COP 21.830.100. Para la oferta, el equipo adoptó como supuestos las probabilidades Baja = 10 %, Media = 30 % y Alta = 60 %, la reserva de gestión del 10 % de la línea base y el honorario del 10 % sobre el presupuesto total.
La curva S semanal acumula la línea base y mantiene aparte el techo total de COP 240.131.100. Las tarifas internas son supuestos declarados. Las cotizaciones y el tratamiento tributario se confirmarán antes de firmar.
Detalle: [[06b-Presupuesto-Curva-S]], libro de presupuesto y curva S.

## 5.6 Evaluación y control del proyecto

**Estado: Cubierta parcialmente (brecha).**
La revisión semanal comparará avance aceptado, fechas, costos y riesgos frente a la línea base; M1–M4 sirven como compuertas contractuales.
Las desviaciones producirán acciones con responsable y comprobación, manteniendo el plan anterior y aprobando los cambios que afecten compromisos.
El control tiene procedimientos y fuentes previstos, pero la medición de calidad y mejora de procesos se completarán en v2.0. Actualmente no existen datos de ejecución que permitan afirmar desempeño real.
Detalle: [[03a-Mapa-Procesos-Caracterizacion]], [[06a-Intro-Estimacion]], [[06b-Presupuesto-Curva-S]] y [[08b-Contrato]].

### 5.6.1 Plan de gestión de requisitos

**Estado: Cubierta.**
La línea base identifica 36 RF, 18 RNF y seis RI; los requisitos se relacionan con módulos, necesidades y pruebas de aceptación.
Los RF tienen HU y criterios; los RNF conservan métricas y umbrales. La verificación entregará matriz hasta componente y prueba; el cambio de requisitos requiere evaluar alcance, horas, costo, fechas y riesgo.
Los proveedores externos se documentan como interfaces y no como actores adicionales. La ambigüedad entre documentos se resolverá con la prelación y el control de cambios del contrato, sin interpretación unilateral.
Detalle: [[02b-Actores]], [[02c-Necesidades-Negocio]], [[02d-Necesidades-Interesados]], [[02e-Requisitos-Interfaz]] y [[08b-Contrato]], cláusulas 1, 3, 7 y 12.

### 5.6.2 Plan de control de cambios de alcance

**Estado: Cubierta.**
RSG-11 trata las adiciones informales como una amenaza a plazo y presupuesto; cualquier solicitud se registrará antes de modificar la línea base.
El equipo distinguirá defecto frente a requisito vigente de funcionalidad nueva y estimará impactos sobre EDT, actividades, costo y aceptación.
Los cambios contractuales necesitan acuerdo escrito; si no se aprueban, permanece el compromiso anterior. Las correcciones obligatorias no se renombrarán como cambios para reducir los 36 RF del cierre.
Detalle: [[04b-Declaracion-Alcance]], [[05a-Intro-Gestion-Riesgos]] y [[08b-Contrato]], cláusula 12.

### 5.6.3 Plan de control del cronograma

**Estado: Cubierta parcialmente (brecha).**
Se revisarán semanalmente avance aceptado, dependencias, vencimientos y holguras; las actividades de integración y pruebas críticas requieren corrección oportuna de bloqueos.
La beta conserva su exposición de 50 %: no se demostró un colchón de cuatro días con los paquetes disponibles sin romper dependencias o superar capacidad. La reserva de ACT-21 se ubica después de M3.
Antes del compromiso se deben confirmar el calendario y la participación del cliente. Una desviación activa reasignación viable y cambio acordado; la contingencia monetaria no garantiza recuperar días.
Detalle: [[06a-Intro-Estimacion]] (viabilidad de la beta), [[06b-Presupuesto-Curva-S]] y [[07c-Proceso-Integracion]].

### 5.6.4 Plan de control del presupuesto

**Estado: Supuesto declarado.**
El seguimiento semanal comparará horas y costo real con curva S y avance aceptado; gastar más no significa completar más trabajo.
El consumo de contingencia tendrá riesgo y decisión asociados; Rg permanece separada de la línea base. El contrato de precio fijo distingue costos internos del precio cobrado al cliente.
Las APIs tienen alerta al 80 % del tope de COP 3.267.000 y bloqueo de nuevo consumo de pago adicional al 100 %, con ampliación por cambio aprobado y asignación contractual del exceso.
Detalle: [[06b-Presupuesto-Curva-S]], [[07e-Proceso-Adquisicion]] y [[08b-Contrato]], cláusulas 5, 6 y 12.

### 5.6.5 Plan de aseguramiento de la calidad

**Estado: Cubierta parcialmente (brecha).**
En el control del proyecto se comprobará que los entregables cumplan requisitos, criterios del hito y procesos acordados antes de aceptar avance o causar pago.
Los informes, trazabilidad y clasificación de defectos respaldarán decisiones; el control incluye latencia antifraude, seguridad, accesibilidad y calidad en uso según su hito aplicable.
La v1.0 planifica pruebas y aceptación. La v2.0 consolida el plan de medición de calidad de la Entrega 2. El proceso de apoyo y la revisión objetiva se desarrollan en 5.8.6.
Detalle: [[07d-Proceso-Verificacion]], [[08b-Contrato]], Anexo 1, y [[07a-Aplicacion-Normativa]].

### 5.6.6 Planes de gestión de subcontratistas

**Estado: Cubierta.**
La adquisición cubre cinco servicios externos, con evaluación técnica, acuerdos, sandboxes y seguimiento del desempeño; RI-06 se excluye de contratación porque es cámara/navegador.
Samuel Andrade coordina proveedores, Danna acepta técnicamente sandboxes y Samuel Gutierrez concilia consumo. Los acuerdos beta se requieren en M1; RI-03 se verifica al cierre de ACT-14, el 23-abr-2027, antes de ACT-19.
Se prevén revisiones quincenales, alternativas para IA y antifraude, tratamiento de incumplimientos y traspaso de cuentas en M4. La dependencia externa no exonera automáticamente al proveedor principal.
Detalle: [[07e-Proceso-Adquisicion]] y [[08b-Contrato]], cláusulas 6 y 10.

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
La v1.0 documenta la planificación y el mecanismo de revisión cruzada. El cotejo normativo figura en B-04. La medición y la mejora se integran en la v2.0.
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
Todo cambio de alcance o análisis de riesgo conservará justificación; antes de entregar se comprobará correspondencia entre versión, pruebas y compromisos. El historial del PMP distinguirá v1.0 de la actualización v2.0.
Detalle: [[03a-Mapa-Procesos-Caracterizacion]], [[07c-Proceso-Integracion]] y [[08b-Contrato]], cláusula 12.

### 5.8.5 Gestión de la información

**Estado: Cubierta.**
La información narrativa se conservará en wiki; requisitos, riesgos y actividades, en issues; el cronograma, en Roadmap; estimaciones y costos, en libros e informes referenciados.
Los resultados de integración/verificación incluirán versión, entorno y anomalías; los datos biométricos tendrán acceso restringido, registros de acceso y condiciones de retención y borrado previstas contractualmente.
Las credenciales no se publicarán en los artefactos; el cierre transferirá documentación y acceso al cliente. Esta adaptación usa configuración y contrato, sin crear un proceso documental adicional separado.
Detalle: [[03a-Mapa-Procesos-Caracterizacion]], [[07c-Proceso-Integracion]], [[07d-Proceso-Verificacion]] y [[08b-Contrato]], cláusulas 16 y 17.

### 5.8.6 Aseguramiento de la calidad

**Estado: Cubierta parcialmente (brecha).**
Como proceso de apoyo, 6.3.8 revisará objetivamente que artefactos y prácticas cumplan planes, normas y rúbrica, y seguirá las no conformidades hasta cierre; 5.6.5 usa esos resultados para controlar el proyecto.
La independencia se adapta a revisión por un integrante distinto del autor y controles automáticos; no existe un equipo SQA externo. El plan asigna revisores y define la evidencia de cada artefacto.
La revisión por pares se registra en GitHub según la matriz de revisión cruzada del equipo. El vínculo con medición y mejora se documenta en la v2.0.
Detalle: [[03a-Mapa-Procesos-Caracterizacion]], [[07c-Proceso-Integracion]] y [[07d-Proceso-Verificacion]]; [[Home]] (revisión cruzada).

### 5.8.7 Medición

**Estado: Cubierta parcialmente (brecha).**
La Entrega 1 ya dispone de tamaño FPA, horas, duración PERT, holgura CPM, costo, reservas y curva S; los RNF tienen umbrales y el Anexo 1 define métodos y momentos de verificación.
El proveedor configura el monitoreo de disponibilidad desde la beta y comprueba con simulacros, antes de M4, un promedio de recuperación inferior a 43 minutos por incidente. La disponibilidad mensual y el MTBF requieren sus propios registros. En operación el cliente calcula esos indicadores y el proveedor corrige los defectos del software durante la garantía.
La v2.0 integrará medidas de producto, calidad en uso y KPI de procesos de la Entrega 2, identificando los valores simulados y su uso en control y mejora.
Detalle: [[06a-Intro-Estimacion]], [[06b-Presupuesto-Curva-S]], [[07d-Proceso-Verificacion]] y [[08b-Contrato]], cláusula 7.4 y Anexo 1 B.

### 5.8.8 Revisiones y auditorías

**Estado: Cubierta parcialmente (brecha).**
El plan de revisión cruzada asigna revisor distinto del autor a cada artefacto y exige completar Pasos 1–7 antes de cerrar el PMP y el contrato.
Durante el desarrollo se prevén revisiones técnicas de interfaces y casos, comprobación de configuración y compuertas M1–M4; las observaciones tendrán criterio, evidencia y seguimiento.
Las auditorías las realiza el equipo. El umbral de M3 y la identificación del Project se documentan en `B-09`.
Detalle: [[07c-Proceso-Integracion]], [[07d-Proceso-Verificacion]], [[08b-Contrato]] y [[Home]] (revisión cruzada).

### 5.8.9 Verificación y validación

**Estado: Cubierta parcialmente (brecha).**
ACT-11/20 verificarán requisitos y regresión sobre versiones integradas; ACT-12/22 validarán con interesados. Se contemplan pruebas funcionales, carga, seguridad, accesibilidad, navegadores y desconexión.
Verificación revisa evidencia frente a RF/RNF; validación comprueba aptitud de uso con los cinco perfiles. Los criterios diferidos de ocho HU se completarán en M4 y no se borrarán por haber aceptado la beta.
El enfoque está definido y queda por completar en v2.0 la medición de calidad. No se presenta como ya aplicado el refinamiento de verificación que resulte del futuro ciclo PDCA.
Detalle: [[07d-Proceso-Verificacion]], [[04c-Modelo-Ciclo-Vida]] y [[08b-Contrato]], Anexo 1.

## 5.9 Planes adicionales

**Estado: Cubierta.**
El dominio exige protección de imágenes y registros antifraude, consentimiento, acceso confidencial, tratamiento de falsos positivos y medidas de accesibilidad frente a gestos solicitados.
El contrato integra estas obligaciones, límites reales del control de pestaña, contingencia manual de apelaciones durante beta y garantía posterior de 90 días con 128 horas provisionadas.
No se requiere entrega en medios físicos ni compra de una pasarela propia; la operación productiva posterior se transfiere al cliente. Estas exclusiones no eliminan seguridad, documentación, transición ni garantía.
Detalle: [[02e-Requisitos-Interfaz]], [[05a-Intro-Gestion-Riesgos]], [[07e-Proceso-Adquisicion]] y [[08b-Contrato]], cláusulas 9, 11 y 16–18.

## 5.10 Material final (anexos/índice)

**Estado: Cubierta.**
El soporte de este PMP reúne EDT, libros FPA/Poker, cronograma PERT/CPM y presupuesto con curva S; los resúmenes permiten reconstruir las cifras sin sumar estimaciones duplicadas.
El Anexo 1 del contrato conserva aceptación por entregable, RNF y criterios diferidos; el Anexo 2 relaciona riesgos con respuestas contractuales. La revisión cruzada se registra en GitHub según la matriz de revisión cruzada del equipo (commits de verificación y comentarios).
La tabla registra las brechas y condiciones para la actualización a v2.0.
Detalle: [[04b-Declaracion-Alcance]], [[06a-Intro-Estimacion]], [[06b-Presupuesto-Curva-S]] y [[08b-Contrato]].

### Brechas, supuestos y plan de cierre

Los responsables y momentos siguientes organizan el cierre propuesto; no constituyen evidencia de que ya se ejecutó. Las filas se reflejan en los estados de sus cláusulas y, por agregación, en sus secciones superiores.

| ID | Cláusulas afectadas | Brecha o condición | Responsable de cierre | Momento y evidencia necesaria |
|---|---|---|---|---|
| B-01 | 5.4.2; 5.6.5; 5.8.6; 5.8.7; 5.8.9 | Medición de calidad y mejora continua parcialmente integradas en v1.0; existen RNF, pruebas, medidas de planificación y acciones correctivas, pero falta el conjunto de E2. | Juan Pablo consolida; responsables de E2 aportan; Samuel Andrade revisa. | v2.0, Entrega 2: integrar medidas de producto y calidad en uso, KPI, PDCA y prácticas; distinguir datos simulados de ejecución real y conservar el historial v1.0→v2.0. |
| B-02 | 5.1.1.2; 5.5.1.1; 5.5.1.2; 5.6.3 | La productividad de 10 h/PF y los supuestos del conteo FPA requieren contraste durante la ejecución. | Juan Pablo y Samuel Gutierrez. | Contrastar los supuestos de diseño y la productividad al ejecutar el proyecto. Reestimar ante cambios aprobados. |
| B-03 | 5.1.1.2; 5.5.2.2; 5.6.3 | Festivos no modelados; fechas nominales no equivalen a plazos contractuales de revisión/corrección en días hábiles colombianos. | Samuel Gutierrez, con revisión de Juan Pablo y acuerdo del cliente. | Antes del compromiso de ejecución: validar calendario y disponibilidad, registrar efecto en hitos, dependencias y contrato; conservar la base nominal mientras no exista cambio aprobado. |
| B-04 | 5.2; 5.8.8; 5.8.9 | **Brecha declarada:** se usó el índice iTeh/SIST para estructurar el PMP. El cotejo íntegro con ISO/IEC/IEEE 16326:2009 queda fuera de la cobertura documentada. | Líderes de tailoring y revisores. | Cerrar la brecha mediante cotejo con el texto íntegro de la edición 2009. |
| B-05 | 5.1; 5.1.1; 5.5.2.2; 5.6.3 | Beta con 50 % de probabilidad aproximada por ruta dominante; no se demostró colchón antes de M3. | Samuel Gutierrez y Juan Pablo, con equipo y cliente. | Antes de aprobar oferta: revisar estimaciones y entregas parciales con evidencia de carga/predecesoras; acordar respuesta RSG-05. No reducir O/M/P, omitir HU ni usar la reserva de M4 como protección de M3. |
| B-06 | 5.5.1.4 | No hay programa detallado de capacitación; la tasa depende de competencias y reutilización por confirmar. | Equipo, coordinado con Juan Pablo. | Antes de aprobar capacidad: comprobar competencias y, si hay faltantes, definir personas, formación, calendario y criterio de salida, ajustando esfuerzo/costo. |
| B-07 | 5.8.6; 5.8.8; preliminares | **Mecanismo:** la revisión cruzada se registra en GitHub según la matriz de revisión cruzada del equipo (commits de verificación y comentarios). | Cuatro integrantes según rotación. Samuel Andrade revisa el PMP. | Registrar observaciones y su resolución en la evidencia de cada artefacto. |
| B-08 | 5.1.1.2; 5.5.1.3; 5.5.2.4; 5.6.4 | **Supuestos declarados de la oferta:** tarifas internas, unidades y costos de APIs, proveedor e impuestos. | Responsables de presupuesto, adquisición y contrato. | Confirmar cotizaciones, condiciones y tratamiento tributario antes de firmar. Conciliar 06b y contrato si cambia el precio. |
| B-09 | 5.8.8 | **Cerrada:** [[06a-Intro-Estimacion]] y `06b` registran 27 HU planificadas para M3, aceptación ≥ 26/36 según el Anexo 1, sección C, y el Project `#22` («PMP — grupo-27»). El Kanban corresponde al Project `#27`. | Autores de `06a`, `06b`, cronograma y sus revisores. | Evidencia documental en [[06a-Intro-Estimacion]] y [[06b-Presupuesto-Curva-S]]. |

**Límite de aplicación:** no se marca ninguna cláusula completa como «No aplica»: todas tienen pertinencia al proyecto, aunque algunas se adapten a servicios web y al equipo académico. La ausencia de medios físicos, hardware por comprar o alta gerencia independiente es una adaptación puntual, no una razón para omitir entrega, recursos, calidad o control.
