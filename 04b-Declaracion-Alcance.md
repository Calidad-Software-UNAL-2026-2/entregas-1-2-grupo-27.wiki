# Paso 4.1-4.2 — Declaración de Alcance, EDT y Entregables

## 1. Objetivos del proyecto

| Objetivo | Descripción |
| -------- | ----------- |
| Objetivo General|Desarrollar una plataforma web integral, accesible, intuitiva y segura (“ProCertify”) que permita administrar exámenes de certificación digital adaptativos y emitir credenciales verificables de forma confiable|
|Gestión de Actores|Implementar módulos diferenciados para candidatos, administradores, organismos de certificación, instituciones educativas y empresas verificadoras con flujos intuitivos (hasta 3 clics para la verificación empresarial)|
|Evaluación Adaptativa e IA|Desarrollar un motor de exámenes con preguntas de opción múltiple (adaptativas según los fallos del candidato) y respuestas abiertas evaluadas automáticamente mediante una API de IA con un umbral mínimo de 70% de compatibilidad frente a una respuesta base| 
|Supervisión y Antifraude|Incorporar mecanismos de control durante la prueba (pantalla completa según la capacidad del navegador, advertencia al intentar cerrar la pestaña o ventana, registro de cada pérdida de foco, autoguardado cada 5 segundos, cierre automático y reconocimiento facial con gestos aleatorios cada 10–30 minutos) sin incrementar el tiempo de carga inicial del examen ni la transición entre preguntas en más de 300 ms|
|Verificación y Analítica|Generar certificados digitales con código QR único (con datos del titular, curso y fecha) consultables en la plataforma, junto con reportes de desempeño y soporte técnico/académico|

## 2. Restricciones del proyecto

| Tipo | Restricción |
| ---- | ----------- |
|Gestión y Tiempo|El proyecto debe desarrollarse en un plazo máximo de 6 meses, entregando una versión beta funcional a los 3 meses para pruebas con usuarios selectos|
|Tecnología y Arquitectura|El sistema debe construirse obligatoriamente bajo una arquitectura de microservicios, utilizando Java y Python en el backend, React en el frontend y una base de datos relacional (SQL)|
|Operativa / Archivos|Los materiales educativos cargados por las instituciones deben tener un tamaño estrictamente menor de 100 MB por archivo (formatos como PDF, MP4, JPG, etc.)|
|Calidad y Rendimiento|Los tiempos de carga de página no deben superar los 2 segundos en condiciones óptimas de red (velocidades de descarga mayores a 20 Mbps) —sin que el sistema antifraude incremente la carga inicial del examen ni la transición entre preguntas en más de 300 ms—, garantizando una disponibilidad del 99.9% y cumplimiento de WCAG 2.1 nivel AA|
|Seguridad y Confiabilidad|Uso obligatorio de cifrado de datos, autenticación de dos factores (2FA) en cuentas protegidas y mantenimiento de un MTBF (tiempo medio entre fallos) de al menos 1,000 horas|


## 3. Qué entra en el alcance

- Ciclo completo de certificación: Registro de candidatos, programación de exámenes, presentación de pruebas en línea y emisión automatizada de certificados digitales con validación por código QR.

- Gestión de contenidos y pruebas: Creación/publicación de exámenes por organismos certificadores y carga de material de estudio (menor a 100 MB) por instituciones educativas.

- Motor inteligente y resiliencia: Lógica adaptativa en preguntas cerradas, calificación asistida por API de IA para preguntas abiertas, temporizador con cierre automático y autoguardado cada 5 segundos ante fallos de red.

- Supervisión activa antifraude mediante pantalla completa cuando el navegador lo permita, advertencia al intentar cerrar la pestaña o ventana, registro de cada pérdida de foco y monitoreo por cámara web con reconocimiento facial y validación de gestos físicos aleatorios.

- Analítica, soporte y medición de calidad: Panel administrativo de reportes, módulo de soporte (dudas técnicas/académicas y quejas) y encuesta automática de satisfacción (escala 1 a 5) tras 1 hora de uso en plataforma.

- Integración de pagos mediante servicio externo: Conexión con una pasarela de pagos externa para gestionar el cobro de certificaciones y material de estudio con costo a los candidatos, así como la dispersión de lo recaudado a organismos de certificación e instituciones educativas descontando la comisión de la plataforma.


## 4. Qué NO entra en el alcance

- Exámenes presenciales o físicos: Administración, logística o digitalización de pruebas realizadas en papel o centros físicos.

- Aplicaciones móviles nativas: Desarrollo de apps dedicadas para iOS o Android (el alcance se limita a una plataforma web compatible con distintos navegadores y dispositivos).

- Creación de contenido académico propio: El equipo de desarrollo de ProCertify no redacta ni produce los cursos, materiales de estudio ni bancos de preguntas (esto es responsabilidad exclusiva de las instituciones educativas y organismos certificadores).

- Desarrollo propio de pasarela de pagos ni facturación compleja: ProCertify no construirá ni operará una pasarela de pagos propia (el procesamiento de pagos se delegará a un servicio externo especializado) ni contempla módulos de contabilidad o emisión de facturación electrónica.


> Los criterios de aceptación y las exclusiones no se redactan como
> secciones separadas: quedan cubiertos implícitamente por los
> requisitos no funcionales y por lo declarado aquí como fuera de alcance.

## 5. EDT / WBS

Autor: Juan Pablo Angel (@jangelz-unal). Revisor: Samuel Andrade (@saandrader19).

La EDT tiene tres niveles: raíz ProCertify, cuatro ramas y 16 paquetes de trabajo nombrados por su entregable. El código WBS identifica el paquete; sus actividades y dependencias se detallan en el cronograma del Paso 6. MOD-00 es transversal y no un undécimo módulo funcional.

```mermaid
flowchart TB
    P["ProCertify"]
    B1["1. Gestión y habilitación"]
    P --> B1
    W1_1["1.1 Línea base de gestión"]
    B1 --> W1_1
    W1_2["1.2 Infraestructura en la nube y CI"]
    B1 --> W1_2
    W1_3["1.3 Acuerdos y sandboxes de APIs"]
    B1 --> W1_3
    B2["2. Incremento 1 — Beta"]
    P --> B2
    W2_1["2.1 Arquitectura de los 10 módulos"]
    B2 --> W2_1
    W2_2["2.2 Diseño técnico y de interfaz Inc. 1"]
    B2 --> W2_2
    W2_3["2.3 Microservicios MOD-01, 02, 04–08"]
    B2 --> W2_3
    W2_4["2.4 Plataforma integrada con RI-01, 02, 04, 05, 06"]
    B2 --> W2_4
    W2_5["2.5 Informe de verificación RF/RNF"]
    B2 --> W2_5
    W2_6["2.6 Beta validada ≥ 70 % HU"]
    B2 --> W2_6
    B3["3. Incremento 2 — Versión final"]
    P --> B3
    W3_1["3.1 Ajustes de la beta y diseño Inc. 2"]
    B3 --> W3_1
    W3_2["3.2 Módulos MOD-03, 09, 10"]
    B3 --> W3_2
    W3_3["3.3 Integración de la pasarela RI-03"]
    B3 --> W3_3
    W3_4["3.4 Verificación integral y regresión"]
    B3 --> W3_4
    W3_5["3.5 Versión final validada"]
    B3 --> W3_5
    B4["4. Cierre"]
    P --> B4
    W4_1["4.1 Documentación técnica y de usuario"]
    B4 --> W4_1
    W4_2["4.2 Acta de aceptación y cierre"]
    B4 --> W4_2
```

![EDT de ProCertify: raíz, cuatro ramas y 16 entregables](images/04b-edt.png)

| WBS | Entregable | Descripción y criterio de terminado | Trazabilidad |
|---|---|---|---|
| 1.1 | Línea base de gestión | PMP, contrato, EDT, cronograma y riesgos consolidados; alcance y requisitos de ambos incrementos acordados. | MOD-00…10; RF-01…36; RNF-01…18; RI-01…06 |
| 1.2 | Infraestructura en la nube y CI | Repositorios, CI, SQL y entornos de prueba/beta/final aprovisionados; despliegue y recuperación probados (6.2.2 Gestión de la infraestructura). | MOD-00; RNF-01…06, RNF-09, RNF-11…12, RNF-16…18; RI-01…06 |
| 1.3 | Acuerdos y sandboxes de APIs | Condiciones, límites de consumo y sandboxes de los cinco proveedores disponibles, con contratos de interfaz y estrategia ante caídas (6.1.1 Adquisición). | MOD-01, 05, 06, 09, 10; RF-01…02, 05…14, 16, 35; RI-01…05 |
| 2.1 | Arquitectura de los 10 módulos | Mapa de microservicios Java/Python, React, SQL y fronteras/API para los diez módulos funcionales, más MOD-00 transversal; decisiones frente a RNF documentadas. | MOD-00…10; RF-01…36; RNF-01…18; RI-01…06 |
| 2.2 | Diseño técnico y de interfaz Inc. 1 | Contratos, modelo de datos, prototipos y casos de prueba diseñados para el alcance beta y revisados por pares. | MOD-01, 02, 04…08; RF-01…04, 12…22, 25…36; RI-01, 02, 04…06 |
| 2.3 | Microservicios MOD-01, 02, 04–08 | Componentes y frontend de los siete módulos beta construidos con pruebas unitarias; incluye encuesta, administración, examen, antifraude, resultados y certificados. | RF-01…04, 12…22, 25…36 (27 RF); RI-01, 02, 04…06 |
| 2.4 | Plataforma integrada con RI-01, 02, 04, 05, 06 | Flujo completo de cuenta a certificado desplegado; IA, antifraude, 2FA, correo y cámara/navegador conectados y fallos de proveedor probados. | MOD-01, 02, 04…08; 27 RF beta; RI-01, 02, 04…06 |
| 2.5 | Informe de verificación RF/RNF | Evidencias contra los criterios que pueden probarse en beta de los 27 RF planificados en el Inc. 1 (los criterios dependientes de MOD-09/MOD-10 se difieren a la regresión de M4 según `08b`, Anexo 1, sección C) y RNF aplicables, con defectos corregidos o decisiones de aceptación documentadas; RNF-15 queda para material en Inc. 2. | MOD-00, 01, 02, 04…08; RNF-01…14, 16…18; RI-01, 02, 04…06 |
| 2.6 | Beta validada ≥ 70 % HU | Informe de validación con una cuenta de cada tipo de usuario, al menos 26/36 HU (≥ 70 %, de las 27 planificadas en el Inc. 1) resueltas en beta (criterios dependientes de MOD-09/MOD-10 diferidos a M4 según contrato `08b`, cláusulas 1.3, 8.1 y Anexo 1, sección C) y ajustes registrados para Inc. 2; revisión manual provisional de apelaciones acordada. | MOD-01, 02, 04…08; RF-01…04, 12…22, 25…36; RI-01, 02, 04…06 |
| 3.1 | Ajustes de la beta y diseño Inc. 2 | Requisitos de material, soporte/apelaciones y pagos revisados con los hallazgos de la beta; diseño detallado aprobado sin repetir la definición global de arquitectura. | MOD-03, 09, 10; RF-05…11, 23…24; RI-02, 03, 05 |
| 3.2 | Módulos MOD-03, 09, 10 | Material, soporte/apelaciones y pagos/comisiones implementados con pruebas unitarias y correcciones beta dentro del alcance acordado. | RF-05…11, 23…24 (9 RF); RI-02, 03, 05 |
| 3.3 | Integración de la pasarela RI-03 | Plataforma completa integrada con la pasarela externa. Se comprueban accesos pagados y cálculo de comisión, y que una confirmación repetida genera un solo cobro y una sola dispersión. | MOD-03, 09, 10 y módulos beta; RF-05…11, 23…24; RI-01…06 |
| 3.4 | Verificación integral y regresión | Informe de pruebas de los 36 RF y 18 RNF, regresión de la beta y correcciones; reserva de tiempo separada por RSG-05 para retrabajo acotado. | MOD-00…10; RF-01…36; RNF-01…18; RI-01…06 |
| 3.5 | Versión final validada | Producto completo validado con interesados y recomendado para entrega. El acta contractual de aceptación se firma una sola vez en 4.2. | MOD-00…10; RF-01…36; RNF-01…18; RI-01…06 |
| 4.1 | Documentación técnica y de usuario | Manuales por perfil, despliegue, operación, APIs y limitaciones revisados y entregables versionados. | MOD-00…10; RF-01…36; RNF-09…12; RI-01…06 |
| 4.2 | Acta de aceptación y cierre | Acta final única con aceptación del cliente, entrega de código/documentación, compromisos de garantía y cierre administrativo. | MOD-00…10; RF-01…36; RNF-01…18; RI-01…06 |

La cobertura planificada de la beta es RF-01…04, RF-12…22 y RF-25…36: 27 de 36 HU (75 %), con umbral contractual mínimo de aceptación de al menos 26 de 36 HU (≥ 70 %) resueltas en beta (los criterios dependientes de MOD-09 o MOD-10 se difieren a la regresión de M4 según `08b`, Anexo 1, sección C; cualquier HU planificada sin resolver dentro del margen de 8.1.a pasa al Inc. 2 sin reducir el cierre de 36/36 HU). El Inc. 2 agrega RF-05…11 y RF-23…24, nueve HU. Los RNF técnicos aplicables se verifican desde la beta y se repiten en la regresión final. RNF-15 se verifica cuando existe material de estudio. Las mediciones de RNF-07, RNF-08 y RNF-09 en beta sirven como diagnóstico y sus umbrales se aplican en M4. La moderación de material y los ajustes por apelaciones se activan en el Inc. 2.

La infraestructura y la adquisición habilitan ambos incrementos; no se duplican como entregables. La arquitectura cubre todo el producto en el Inc. 1. La validación técnica final de 3.5 alimenta la única aceptación contractual y el cierre de 4.2.

## 6. Índice de entregables del proyecto

A continuación se enumeran todos los artefactos que componen el proyecto (Entrega 1 y Entrega 2), dónde viven y qué contienen, a modo de índice rápido del repositorio.

### Entrega 1 — PMP inicial y Contrato

| Artefacto | Ubicación | Contenido, según la rúbrica |
|---|---|---|
| Portada y estado del proyecto | Wiki: [[Home]] | Reparto de los ejercicios de *tailoring* del equipo y tablero de estado de las Entregas 1 y 2. |
| Extensión del modelo verbal | Wiki: [[01-Extension-Modelo-Verbal]] | Enunciado original intacto y extensiones del equipo en cursiva (funcionalidad adicional antifraude y requisito de calidad ≤ 300 ms, más aclaraciones de alcance). |
| Tailoring de requisitos *(referencia)* | Wiki: [[02a-Tailoring-Normativo-Requisitos]] | Ejemplo resuelto de *tailoring* de ISO/IEC/IEEE 12207 y CMMI articulado con BABOK v3. Material de referencia del curso; no se edita. |
| Actores | Wiki: [[02b-Actores]] | Cinco actores directos (Candidato, Administrador, Organismo de certificación, Institución educativa y Empresa externa). Por indicación del docente, los servicios externos se modelan como interfaces y no como actores. |
| Necesidades del negocio | Wiki: [[02c-Necesidades-Negocio]] | Ocho necesidades de negocio (`N-01`–`N-08`) depuradas como intenciones de mercado según BABOK v3. |
| Necesidades de los interesados | Wiki: [[02d-Necesidades-Interesados]] | Cuarenta y cuatro necesidades (`NI-01`–`NI-44`) trazadas a los cinco actores y a `N-01`–`N-08`. |
| Requisitos de interfaz | Wiki: [[02e-Requisitos-Interfaz]] | Seis interfaces externas (`RI-01` a `RI-06`: IA, antifraude, pasarela de pagos, 2FA, correo y cámara/navegador). |
| Requisitos funcionales y no funcionales | Issues: `#1`–`#11` (`tipo:modulo`), `#12`–`#65` (`36 RF` y `18 RNF`, sub-issues) + Project, vista **Registro de Requisitos** | Requisitos de solución agrupados por módulo, con historias de usuario, criterios de aceptación y métricas de calidad. |
| Mapa de procesos (completo) | Wiki: [[03a-Mapa-Procesos-Caracterizacion]] | Selección justificada de 15 procesos de la ISO/IEC/IEEE 12207:2017 (estratégicos, clave y de apoyo), desglose de Entradas, Actividades, Salidas y Recursos, y diagrama del mapa. |
| Mapa de procesos clave (generado) | [docs/mapa-procesos.md](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27/blob/main/docs/mapa-procesos.md) | Representación de los 7 procesos clave generada automáticamente por GitHub Actions. |
| Tailoring de planificación *(referencia)* | Wiki: [[04a-Tailoring-Normativo-Planificacion-Proyecto]] | Ejemplo resuelto de *tailoring* de ISO/IEC/IEEE 12207 (6.3.1 a) y CMMI (PP). Material de referencia del curso; no se edita. |
| Alcance, EDT y entregables | Wiki: [[04b-Declaracion-Alcance]] | Objetivos, restricciones, qué entra y qué no entra en el alcance, EDT/WBS de 16 paquetes con diagrama y este índice de entregables. |
| Modelo de ciclo de vida | Wiki: [[04c-Modelo-Ciclo-Vida]] | Ciclo de vida incremental en dos entregas (beta en mes 3 con 27/36 RF = 75 %; versión final en mes 6 con 9 RF restantes) y su diagrama. |
| Introducción y tailoring de riesgos (T5) | Wiki: [[05a-Intro-Gestion-Riesgos]] | *Tailoring* de ISO 6.3.4 y CMMI `RSKM` con citas textuales, escalas de valoración y narrativa de implementación (sección 3) conectada a los 17 riesgos. |
| Registro de riesgos | Issues `#66 [RSG-01]`–`#82 [RSG-17]` (label `riesgo`) + Project, vista **Registro de Riesgos** | Línea base de 17 riesgos (15 amenazas y 2 oportunidades) con causa, efecto, responsable, análisis cualitativo `P × I`, estrategia y plan de acción. |
| Estimación: tailoring (T6), FPA y Planning Poker | Wiki: [[06a-Intro-Estimacion]] (con libro `estimacion-FPA-PlanningPoker.xlsx`) | *Tailoring* de ISO 6.3.1 b) y CMMI `PP`/`PMC` con citas textuales, conteo FPA (295 PF sin ajustar / 336,30 PF ajustados) y resultados de Planning Poker y contraste por módulo e incremento. |
| Cronograma, PERT y ruta crítica | Milestones `M1`–`M4` + 24 Issues `#83 [ACT-01]`–`#106 [ACT-24]` (labels `actividad`, `ruta-critica`) + Project, vista **Roadmap** | Cronograma de 26 semanas (beta en semana 13, final en semana 26) con estimación PERT en días hábiles, análisis CPM, reserva por `#75 [RSG-05]` y diagrama de Gantt en Roadmap. |
| Presupuesto y curva S | Wiki: [[06b-Presupuesto-Curva-S]] (con libro y gráfico `curva-s.png`) | Costo estimado (`C`), reserva de contingencia por VME (`Rc`), línea base (`C + Rc`), reserva de gestión (`Rg`), precio fijo del contrato, curva S semanal y resumen del trabajo en Projects. |
| Aplicación normativa (selección) | Wiki: [[07a-Aplicacion-Normativa]] | Tablas de procesos frente a RNF, riesgos y ruta crítica, y selección justificada de los tres procesos críticos siguiendo el principio de Pareto. |
| Molde de caracterización *(intacto)* | Wiki: [[07b-Molde-Caracterizacion-Proceso]] | Plantilla base del Paso 7; no se modifica. |
| Proceso crítico 1 — Integración (T7-1) | Wiki: [[07c-Proceso-Integracion]] | Caracterización normativa de `6.4.8 Integración` (ISO 12207 + CMMI `PI`) con citas textuales y narrativa de implementación (`@pdanna632`). |
| Proceso crítico 2 — Verificación (T7-2) | Wiki: [[07d-Proceso-Verificacion]] | Caracterización normativa de `6.4.9 Verificación` (ISO 12207 + CMMI `VE`) con citas textuales y narrativa de implementación (`@sgutierrezbe`). |
| Proceso crítico 3 — Adquisición (T7-3) | Wiki: [[07e-Proceso-Adquisicion]] | Caracterización normativa de `6.1.1 Adquisición` (ISO 12207 + CMMI `SAM`) con citas textuales y narrativa de implementación (trabajo conjunto, coordina `@saandrader19`). |
| Plan de Gestión del Proyecto (PMP v1.0) | Wiki: [[08a-PMP]] | Consolidación redactada del PMP bajo la estructura ISO/IEC/IEEE 16326:2009 con declaración explícita de brechas. |
| Contrato | Wiki: [[08b-Contrato]] | Contrato de desarrollo de software a precio fijo por hitos (4 pagos sobre M1–M4), Anexo 1 de entregables con el protocolo de carga de M4 y Anexo 2 con la trazabilidad de los 17 riesgos. |

### Entrega 2 — Plan de calidad y actualización del PMP

| Artefacto | Ubicación | Contenido, según la rúbrica |
|---|---|---|
| Selección de características de producto | Wiki: [[E2-01a-Seleccion-Caracteristicas]] | Evaluación de las 8 características de la ISO/IEC 25010:2011: 4 incluidas (Eficiencia de desempeño, Fiabilidad, Seguridad y Usabilidad) y 4 excluidas con justificación. |
| Plan de medición de producto | Issues `#107 [CAR-01]`–`#116 [CAR-04]` (`tipo:caracteristica-calidad`) y `#108 [MED-01]`–`#118 [MED-08]` (`tipo:medida-producto`, `origen:rnf`/`origen:implicita`) + Project, vista **Plan de Medición** | Cuatro características y ocho medidas de la ISO/IEC 25023:2016 con objetivo GQM (Basili), definición operativa, escala y umbral justificado (7 ligadas a RNF y 1 necesidad implícita de no repudio). |
| Calidad en uso | Wiki: [[E2-02a-Calidad-En-Uso]] | Tres escenarios de uso (`ESC-01`–`ESC-03`), selección justificada de 3 de las 5 características (Efectividad, Eficiencia y Satisfacción) y 3 medidas ISO/IEC 25022:2016 ligadas a `#107 [CAR-01]`–`#116 [CAR-04]`. |
| Molde de KPI de proceso *(intacto)* | Wiki: [[E2-03a-Molde-KPI-Proceso]] | Plantilla base del Paso 3 de Entrega 2; no se modifica. |
| KPI de `6.4.8 Integración` | Wiki: [[E2-03b-KPI-Integracion]] | Objetivo GQM, 4 preguntas trazadas a RNF/riesgos/ruta crítica y 3 KPI de proceso (`KPI-INT-1` a `KPI-INT-3`) con meta, umbral de alerta y controles anti-Goodhart. |
| KPI de `6.4.9 Verificación` | Wiki: [[E2-03c-KPI-Verificacion]] | Objetivo GQM, 4 preguntas y 3 KPI de proceso (`KPI-VER-1` a `KPI-VER-3`), incluida la línea base simulada de `KPI-VER-2` (`20,0 %`) que activa el PDCA. |
| KPI de `6.1.1 Adquisición` | Wiki: [[E2-03d-KPI-Adquisicion]] | Objetivo GQM, 4 preguntas y 3 KPI de proceso (`KPI-ADQ-1` a `KPI-ADQ-3`) sobre acuerdos/sandboxes, incidencias con proveedores y ejecución presupuestal de APIs. |
| Ciclo de mejora continua (PDCA) | Wiki: [[E2-04a-Ciclo-PDCA]] | Ciclo PDCA simulado sobre `6.4.9 Verificación` (`KPI-VER-2`: `20,0 %` → `8,3 %` en piloto `[MOD-03]`), con disparo, Ishikawa, 5 porqués, hipótesis, plan, piloto, verificación y estandarización. |
| Prácticas de mejora continua | Wiki: [[E2-05a-Practicas-Mejora-Continua]] | Tres prácticas permanentes (2 técnicas y 1 de gestión) integradas al ciclo incremental y conectadas a los 9 KPI de `6.4.8`, `6.4.9` y `6.1.1`. |
| PMP actualizado (v2.0) | Wiki: [[08a-PMP]] *(actualizado sobre la misma página de Entrega 1)* | Historial de revisiones (`v1.0` → `v2.0`) y actualización de secciones de la ISO/IEC/IEEE 16326:2009 con el plan de calidad, los KPI, la estandarización del PDCA y las prácticas continuas. |

> **Nota:** cualquier página de wiki nueva que se genere durante el proyecto debe añadirse **tanto a este índice como a la barra de navegación** ([[_Sidebar]]). Un artefacto que no aparece en ninguno de los dos lugares se considera, a efectos prácticos, inexistente para quien lo califica.
