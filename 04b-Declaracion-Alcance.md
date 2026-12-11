# Paso 4.1-4.2 — Declaración de Alcance, EDT y Entregables

## 1. Objetivos del proyecto

| Objetivo | Descripción |
| -------- | ----------- |
| Objetivo General|Desarrollar una plataforma web integral, accesible, intuitiva y segura (“ProCertify”) que permita administrar exámenes de certificación digital adaptativos y emitir credenciales verificables de forma confiable|
|Gestión de Actores|Implementar módulos diferenciados para candidatos, administradores, organismos de certificación, instituciones educativas y empresas verificadoras con flujos intuitivos (ej. máximo 5 clics para inscripción de candidatos y 3 clics para verificación empresarial)|
|Evaluación Adaptativa e IA|Desarrollar un motor de exámenes con preguntas de opción múltiple (adaptativas según los fallos del candidato) y respuestas abiertas evaluadas automáticamente mediante una API de IA con un umbral mínimo de 70% de compatibilidad frente a una respuesta base| 
|Supervisión y Antifraude|Incorporar mecanismos de control durante la prueba (bloqueo de cambio de pestaña/ventana, autoguardado cada 5 segundos, cierre automático y reconocimiento facial con gestos aleatorios cada 10–30 minutos) sin incrementar el tiempo de carga inicial del examen ni la transición entre preguntas en más de 300 ms|
|Verificación y Analítica|Generar certificados digitales con código QR único (con datos del titular, curso y fecha) consultables en la plataforma, junto con reportes de desempeño y soporte técnico/académico|

## 2. Restricciones del proyecto

| Tipo | Restricción |
| ---- | ----------- |
|Gestión y Tiempo|El proyecto debe desarrollarse en un plazo máximo de 6 meses, entregando una versión beta funcional a los 3 meses para pruebas con usuarios selectos|
|Tecnología y Arquitectura|El sistema debe construirse obligatoriamente bajo una arquitectura de microservicios, utilizando Java y Python en el backend, React en el frontend y una base de datos relacional (SQL)|
|Operativa / Archivos|Los materiales educativos cargados por las instituciones no pueden superar un peso máximo de 100 MB por archivo (formatos como PDF, MP4, JPG, etc.)|
|Calidad y Rendimiento|Los tiempos de carga de página no deben superar los 2 segundos en condiciones óptimas de red (velocidades de descarga mayores a 20 Mbps) —sin que el sistema antifraude incremente la carga inicial del examen ni la transición entre preguntas en más de 300 ms—, garantizando una disponibilidad del 99.9% y cumplimiento de estándares internacionales de accesibilidad (WCAG)|
|Seguridad y Confiabilidad|Uso obligatorio de cifrado de datos, autenticación de dos factores (2FA) y mantenimiento de un MTBF (tiempo medio entre fallos) de al menos 1,000 horas|


## 3. Qué entra en el alcance

-Ciclo completo de certificación: Registro de candidatos, programación de exámenes, presentación de pruebas en línea y emisión automatizada de certificados digitales con validación por código QR.

-Gestión de contenidos y pruebas: Creación/publicación de exámenes por organismos certificadores y carga de material de estudio (menor a 100 MB) por instituciones educativas.

-Motor inteligente y resiliencia: Lógica adaptativa en preguntas cerradas, calificación asistida por API de IA para preguntas abiertas, temporizador con cierre automático y autoguardado cada 5 segundos ante fallos de red.

-Supervisión activa (Proctoring): Bloqueo de navegación fuera de la ventana del examen y monitoreo por cámara web con reconocimiento facial y validación de gestos físicos aleatorios.

-Analítica, soporte y medición de calidad: Panel administrativo de reportes, módulo de soporte (dudas técnicas/académicas y quejas) y encuesta automática de satisfacción (escala 1 a 5) tras 1 hora de uso en plataforma.

-Integración de pagos mediante servicio externo: Conexión con una pasarela de pagos externa para gestionar el cobro de certificaciones y material de estudio con costo a los candidatos, así como la dispersión de lo recaudado a organismos de certificación e instituciones educativas descontando la comisión de la plataforma.


## 4. Qué NO entra en el alcance

-Exámenes presenciales o físicos: Administración, logística o digitalización de pruebas realizadas en papel o centros físicos.

-Aplicaciones móviles nativas: Desarrollo de apps dedicadas para iOS o Android (el alcance se limita a una plataforma web compatible con distintos navegadores y dispositivos).

-Creación de contenido académico propio: El equipo de desarrollo de ProCertify no redacta ni produce los cursos, materiales de estudio ni bancos de preguntas (esto es responsabilidad exclusiva de las instituciones educativas y organismos certificadores).

-Desarrollo propio de pasarela de pagos ni facturación compleja: ProCertify no construirá ni operará una pasarela de pagos propia (el procesamiento de pagos se delegará a un servicio externo especializado) ni contempla módulos de contabilidad o emisión de facturación electrónica.
EDT/WBS


> Los criterios de aceptación y las exclusiones no se redactan como
> secciones separadas: quedan cubiertos implícitamente por los
> requisitos no funcionales y por lo declarado aquí como fuera de alcance.

## 5. EDT / WBS

_Herramienta libre (diagrams.net, PowerPoint, Excel, a mano, etc.).
Arrastra la imagen/captura directamente a este editor — GitHub la sube
y genera el enlace automáticamente._
<img width="782" height="592" alt="diagrama" src="https://github.com/user-attachments/assets/0a8b8af1-84bd-40fe-855f-d1e4cb4aba5e" />

<!-- -->

## 6. Índice de entregables del proyecto

A continuación se enumeran todos los artefactos que componen este proyecto, dónde viven y qué contienen, a modo de índice rápido de todo el repositorio.

| Artefacto                                         | Ubicación                                                                                          | Contenido, según la rúbrica                                                                                                                                                                                                                |
| ------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Extensión del modelo verbal                       | Wiki: `01-Extension-Modelo-Verbal`                                                                 | Funcionalidad adicional no contemplada explícitamente en el enunciado, junto con el requisito de calidad asociado, señaladas como decisión del equipo.                                                                                     |
| Tailoring de requisitos (referencia)              | Wiki: `02a-Tailoring-Normativo-Requisitos`                                                         | Ejemplo resuelto de _tailoring_ de ISO/IEC/IEEE 12207 y CMMI, articulado con BABOK v3, para el proceso de requisitos. Material de referencia, no es un entregable evaluable por sí mismo.                                                  |
| Actores                                           | Wiki: `02b-Actores`                                                                                | Actores y roles mencionados o inferibles del modelo verbal y de su extensión.                                                                                                                                                              |
| Necesidades del negocio                           | Wiki: `02c-Necesidades-Negocio`                                                                    | El porqué de alto nivel del proyecto: qué problema de negocio resuelve.                                                                                                                                                                    |
| Necesidades de los interesados                    | Wiki: `02d-Necesidades-Interesados`                                                                | Necesidades derivadas de los actores y de las necesidades de negocio: qué requiere cada actor para que la necesidad de negocio se satisfaga.                                                                                               |
| Requisitos de interfaz                            | Wiki: `02e-Requisitos-Interfaz`                                                                    | Interacciones con otros sistemas o servicios mencionados o inferidos (APIs, pasarelas de pago, notificaciones, etc.).                                                                                                                      |
| Requisitos funcionales/no funcionales             | Issues: módulos (`tipo:modulo`, issues padre) y requisitos (`tipo:funcional` / `tipo:no-funcional`, sub-issues) + Project, vista **Registro de Requisitos** | Requisitos de solución: funcionales, agrupados por módulo del sistema, y no funcionales.                                                                                                                                                   |
| Mapa de procesos (completo)                       | Wiki: `03a-Mapa-Procesos-Caracterizacion`                                                           | Selección justificada de los procesos del ciclo de vida (estratégicos, de apoyo y clave), con su desglose de Entradas, Actividades, Salidas y Recursos, y el diagrama del mapa de procesos resultante.                                     |
| Mapa de procesos (clave, generado)                | `docs/mapa-procesos.md`                                                                            | Representación interactiva, generada por el workflow de GitHub Actions, de las Entradas, Actividades, Salidas y Recursos de los procesos clave seleccionados.                                                                              |
| Tailoring de planificación (referencia)           | Wiki: `04a-Tailoring-Normativo-Planificacion-Proyecto`                                             | Ejemplo resuelto de _tailoring_ de ISO/IEC/IEEE 12207 y CMMI para el proceso de planificación del proyecto. Material de referencia, no es un entregable evaluable por sí mismo.                                                            |
| Alcance, EDT y entregables                        | Wiki: `04b-Declaracion-Alcance`                                                                    | Objetivos, restricciones, declaración de alcance (qué entra y qué no entra en el proyecto) y Estructura de Desglose del Trabajo (EDT/WBS), con su diagrama correspondiente.                                                                |
| Modelo de ciclo de vida                           | Wiki: `04c-Modelo-Ciclo-Vida`                                                                      | Definición formal y justificada del modelo de ciclo de vida del proyecto, a partir del mapa de procesos del Paso 3, con su representación gráfica.                                                                                         |
| Introducción a gestión de riesgos                 | Wiki: `05a-Intro-Gestion-Riesgos`                                                                   | _Tailoring_ de ISO/IEC/IEEE 12207 y CMMI aplicado a la gestión de riesgos, con cita textual de las cláusulas seleccionadas, e introducción de cómo el equipo la abordará.                                                                  |
| Registro de riesgos                               | Issues (label `riesgo`) + Project, vista **Registro de Riesgos**                                   | Riesgos identificados, documentados con causa, efecto, responsable, análisis cualitativo (probabilidad × impacto) y plan de acción, consolidados como línea base de riesgos del proyecto.                                                  |
| Introducción a estimación + FPA/Planning Poker    | Wiki: `06a-Intro-Estimacion`                                                                        | _Tailoring_ de ISO/IEC/IEEE 12207 y CMMI aplicado a la estimación, el cronograma y el presupuesto, con cita textual de las cláusulas seleccionadas; estimación de esfuerzos mediante Análisis de Puntos de Función (FPA) y Planning Poker. |
| Cronograma, PERT y ruta crítica                   | Issues (label `actividad`) + Project, vista **Roadmap**                                            | Cronograma por hitos y actividades, con estimación PERT (optimista, más probable, pesimista), análisis de ruta crítica y diagrama de Gantt.                                                                                                |
| Presupuesto y curva S                             | Wiki: `06b-Presupuesto-Curva-S`                                                                     | Presupuesto con reservas de contingencia y de gestión, integrado en una tabla o gráfico de curva S.                                                                                                                                        |
| Aplicación normativa (identificación y selección) | Wiki: `07a-Aplicacion-Normativa`                                                                   | Identificación de los procesos involucrados en la gestión de calidad, riesgos y ruta crítica, y selección justificada de un mínimo de tres procesos críticos, siguiendo el principio de Pareto.                                            |
| Caracterización de procesos (una por proceso)     | Wiki: `07b-Molde-Caracterizacion-Proceso` (molde, no se modifica) y una página por proceso (`07c-Proceso-<Nombre>`, `07d-Proceso-<Nombre>`, ...)                  | Caracterización de cada proceso seleccionado según ISO/IEC/IEEE 12207 y CMMI, con cita textual de cada cláusula, y narrativa de implementación que integra explícitamente todos los elementos seleccionados.                               |
| PMP                                               | Wiki: `08a-PMP`                                                                                    | Estructura del Plan de Gestión del Proyecto según la ISO 16326:2009, con la cobertura explícita de cada sección de la norma a partir de lo desarrollado en los Pasos 1 a 7.                                                                |
| Contrato                                          | Wiki: `08b-Contrato`                                                                               | Contrato del proyecto, según la forma y estructura explicada en clase.                                                                                                                                                                     |

> **Nota:** cualquier página de wiki nueva que se genere durante el proyecto (por ejemplo, al duplicar el molde de caracterización del Paso 7 para procesos adicionales) debe añadirse **tanto a este índice como a la barra de navegación** (`_Sidebar.md`). Un artefacto que no aparece en ninguno de los dos lugares se considera, a efectos prácticos, inexistente para quien lo califica.
