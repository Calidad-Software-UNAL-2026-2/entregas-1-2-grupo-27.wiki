# Paso 3 — Mapa de Procesos y Modelo de Ciclo de Vida

## 1. Qué se hace aquí y qué se hace en GitHub Actions

Esta página es el lugar donde se caracteriza el **mapa de procesos completo** del proyecto: procesos **estratégicos**, **de apoyo** y **clave/misionales**.

El workflow de GitHub Actions (`.github/workflows/mapa-procesos-*.yml`), que genera [docs/mapa-procesos.md](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27/blob/main/docs/mapa-procesos.md), **solo representa los procesos clave/misionales** — es decir, los procesos técnicos del ciclo de vida del software (p. ej. Requisitos, Diseño, Implementación, Testing). Los procesos estratégicos y de apoyo **no se representan ahí**: se caracterizan únicamente en esta página.

En resumen:

| Tipo de proceso | Dónde se caracteriza |
|---|---|
| Estratégico | Solo aquí |
| De apoyo | Solo aquí |
| Clave / misional | Aquí **y** en [docs/mapa-procesos.md](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27/blob/main/docs/mapa-procesos.md) (vía el workflow de Actions) |

## 2. Selección y tailoring de procesos

De los procesos de ciclo de vida de la **ISO/IEC/IEEE 12207:2017** se seleccionan **15**, los pertinentes al alcance de ProCertify declarado en `04b-Declaracion-Alcance`: una plataforma web de certificación en línea, construida con microservicios (Java y Python en el backend, React en el frontend y SQL), que depende de servicios externos (IA, antifraude, pasarela de pagos, 2FA y correo, ver `02e-Requisitos-Interfaz`), con una versión beta a los 3 meses y la versión final a los 6 meses.

| Proceso (cláusula 12207:2017) | Tipo | Por qué se incluye |
|---|---|---|
| 6.1.2 Suministro | Estratégico | El equipo actúa como proveedor de ProCertify ante el cliente; el acuerdo se formaliza en `08b-Contrato` |
| 6.3.1 Planificación del proyecto | Estratégico | Convierte el alcance y los requisitos en EDT, cronograma y presupuesto para cumplir el plazo de 6 meses |
| 6.3.2 Evaluación y control del proyecto | Estratégico | Hace seguimiento a los hitos de la beta (3 meses) y de la versión final (6 meses) y corrige desviaciones |
| 6.3.4 Gestión de riesgos | Estratégico | El proyecto depende de APIs externas, maneja datos biométricos y tiene picos de carga en exámenes |
| 6.4.2 Definición de necesidades y requisitos de los interesados | Clave | Es el origen de todo lo que se construye: necesidades `N-XX`/`NI-XX` y requisitos `[RF]`/`[RNF]` |
| 6.4.4 Definición de la arquitectura | Clave | La arquitectura de microservicios y la integración con 6 interfaces externas condicionan el cumplimiento de los RNF |
| 6.4.5 Definición del diseño | Clave | Cada módulo (`[MOD-00]` a `[MOD-10]`) requiere diseño detallado de servicios, datos e interfaz |
| 6.4.7 Implementación | Clave | Construye los microservicios, el frontend y la base de datos |
| 6.4.8 Integración | Clave | Une los microservicios entre sí y con los servicios externos `RI-01` a `RI-06` |
| 6.4.9 Verificación | Clave | Comprueba los criterios de aceptación de los RF y las métricas de los RNF (≤ 2 s, ≤ 300 ms, 99,9 %, TLS 1.3, WCAG AA) |
| 6.4.11 Validación | Clave | La beta con usuarios selectos decide el visto bueno (70 % de historias de usuario) y la validación final verifica la usabilidad (SUS ≥ 80) |
| 6.1.1 Adquisición | De apoyo | ProCertify no construye la IA, el antifraude, la pasarela, el 2FA ni el correo: los adquiere a proveedores |
| 6.3.5 Gestión de la configuración | De apoyo | Cuatro personas trabajan en paralelo sobre código, wiki e issues con línea base de requisitos |
| 6.3.8 Aseguramiento de la calidad | De apoyo | Asegura que los productos y los procesos cumplan lo planificado (revisión cruzada entre integrantes) |
| 6.2.2 Gestión de la infraestructura | De apoyo | La disponibilidad del 99,9 % y la escalabilidad exigen entornos en la nube; el proyecto usa GitHub como infraestructura de trabajo |

**Procesos que no se seleccionan:**

- **6.2.1 Gestión del modelo de ciclo de vida, 6.2.3 Gestión del portafolio, 6.2.4 Gestión de recursos humanos, 6.2.5 Gestión de la calidad y 6.2.6 Gestión del conocimiento:** son procesos de la organización, no de un proyecto único de 6 meses con un equipo fijo de 4 personas. El control de calidad del proyecto lo cubre 6.3.8.
- **6.3.3 Gestión de decisiones y 6.3.6 Gestión de la información:** las decisiones se toman en las reuniones del equipo y quedan en los issues y la wiki, cuyo control ya cubre 6.3.5.
- **6.3.7 Medición:** se trabaja en la Entrega 2 (plan de medición y KPI).
- **6.4.1 Análisis del negocio o la misión:** el problema y la oportunidad ya los define el modelo verbal (`01-Extension-Modelo-Verbal`).
- **6.4.3 Definición de requisitos del sistema/software:** los `[RF]` y `[RNF]` se escriben directamente como requisitos del software dentro de 6.4.2.
- **6.4.6 Análisis del sistema:** los análisis de rendimiento y capacidad se hacen dentro de 6.4.4 al evaluar la arquitectura frente a los RNF.
- **6.4.10 Transición:** el despliegue de la beta y de la versión final se trata dentro de 6.4.8 y 6.4.11.
- **6.4.12 Operación, 6.4.13 Mantenimiento y 6.4.14 Disposición final (*Disposal*):** ocurren después de entregar la versión final, fuera del horizonte de 6 meses del proyecto. El soporte correctivo durante la garantía de 90 días no requiere 6.4.13: se cubre dentro de **6.1.2 Suministro**, actividad e) «Deliver and support the product or service.» *(Trad.: «Entregar y dar soporte al producto o servicio.»)* (ISO/IEC/IEEE 12207:2017, p. 28). La operación de la plataforma después de la entrega corresponde al cliente (`08b-Contrato`, cláusulas 3 y 7.4).

## 3. Caracterización de los procesos

### 3.1 Procesos estratégicos

### Proceso: 6.1.2 Suministro

- **Tipo:** Estratégico
- **Justificación de la selección:** el equipo presenta ProCertify como respuesta a una licitación y actúa como proveedor ante el cliente. Este proceso define qué se entrega, cuándo (beta a los 3 meses y versión final a los 6 meses) y con qué condiciones de aceptación.
- **Entradas:** modelo verbal extendido (`01`), declaración de alcance (`04b`), presupuesto (`06b`), registro de riesgos (`[RSG-XX]`).
- **Actividades:** preparar la propuesta (PMP, `08a`); negociar y acordar el contrato (`08b`); ejecutar lo acordado; entregar la beta y la versión final; gestionar la aceptación del cliente y el cierre del contrato.
- **Salidas:** contrato acordado, entregas aceptadas (beta y versión final), registro de aceptación del cliente.
- **Recursos:** los 4 integrantes del equipo, la estructura de contrato vista en clase (procesos de acuerdo), la wiki del proyecto.

### Proceso: 6.3.1 Planificación del proyecto

- **Tipo:** Estratégico
- **Justificación de la selección:** convierte el alcance y los requisitos en un plan realizable dentro del plazo de 6 meses. Es el proceso que se adapta en `04a-Tailoring-Normativo-Planificacion-Proyecto`.
- **Entradas:** requisitos (`[RF]`/`[RNF]` en el Project, vista *Registro de Requisitos*), alcance (`04b`), modelo de ciclo de vida (`04c`), estimaciones por Puntos de Función y Planning Poker.
- **Actividades:** definir el proyecto y su EDT; estimar el esfuerzo; construir el cronograma con PERT/CPM (Milestones e issues `[ACT-XX]`); definir el presupuesto y la curva S; asignar responsables.
- **Salidas:** EDT (`04b`), cronograma (vista *Roadmap*), presupuesto y curva S (`06b`), PMP (`08a`).
- **Recursos:** GitHub Projects (vista *Roadmap*) y Milestones, hoja de cálculo de estimación, sesión de Planning Poker, los 4 integrantes.

### Proceso: 6.3.2 Evaluación y control del proyecto

- **Tipo:** Estratégico
- **Justificación de la selección:** la beta debe llegar a los 3 meses con el 70 % de las historias de usuario resueltas y la versión final a los 6 meses; sin seguimiento, las desviaciones se descubren tarde.
- **Entradas:** cronograma y presupuesto aprobados, estado de los issues y Milestones, curva S planificada.
- **Actividades:** comparar el avance real con el plan (curva S y *Roadmap*); revisar el cumplimiento de cada hito; definir acciones correctivas; controlar los cambios a la línea base (todo cambio se justifica con un comentario en el issue).
- **Salidas:** informes de avance, acciones correctivas, solicitudes de cambio aprobadas o rechazadas, línea base actualizada.
- **Recursos:** vistas del GitHub Project, Milestones, curva S, reuniones de seguimiento del equipo.

### Proceso: 6.3.4 Gestión de riesgos

- **Tipo:** Estratégico
- **Justificación de la selección:** ProCertify depende de servicios externos (IA, antifraude, pasarela de pagos), trata imágenes y registros biométricos confidenciales y tiene picos de carga en las fechas de examen. Estos riesgos afectan las decisiones de alcance, cronograma y presupuesto.
- **Entradas:** requisitos, alcance, cronograma, supuestos y restricciones del proyecto.
- **Actividades:** planificar la gestión de riesgos; identificar los riesgos; analizarlos (probabilidad × impacto); definir la estrategia de tratamiento (evitar, transferir, mitigar o aceptar) y su plan de acción; monitorearlos durante el proyecto.
- **Salidas:** registro de riesgos (issues `[RSG-XX]`, vista *Registro de Riesgos*), planes de tratamiento, `05a-Intro-Gestion-Riesgos`.
- **Recursos:** formulario de issue *Riesgo*, GitHub Project, los 4 integrantes con un responsable por riesgo.

### 3.2 Procesos de apoyo

### Proceso: 6.1.1 Adquisición

- **Tipo:** De apoyo
- **Justificación de la selección:** ProCertify no construye su propio servicio de IA, agente antifraude, pasarela de pagos, 2FA ni servicio de correo (`04b`, sección 4): los adquiere a proveedores externos.
- **Entradas:** requisitos de interfaz `RI-01` a `RI-05`, RNF de seguridad y disponibilidad, presupuesto.
- **Actividades:** definir los requisitos de cada servicio; evaluar y seleccionar proveedores; acordar condiciones (costos, niveles de servicio, tratamiento de datos); recibir y aceptar el servicio contratado.
- **Salidas:** acuerdos con proveedores, credenciales de acceso a las APIs, niveles de servicio acordados.
- **Recursos:** presupuesto del proyecto, documentación de las APIs de los proveedores, responsable del equipo.

### Proceso: 6.3.5 Gestión de la configuración

- **Tipo:** De apoyo
- **Justificación de la selección:** cuatro personas trabajan en paralelo sobre el código, la wiki y los issues, y los requisitos tienen una línea base que no puede cambiar sin control.
- **Entradas:** artefactos del proyecto (código, páginas de la wiki, issues), línea base de requisitos.
- **Actividades:** identificar los elementos de configuración; controlar versiones con Git (commits y ramas); controlar los cambios a la línea base; auditar que lo entregado coincida con lo aprobado.
- **Salidas:** líneas base, historial de versiones, registro de cambios en los issues.
- **Recursos:** Git y GitHub (repositorio principal y repositorio de la wiki).

### Proceso: 6.3.8 Aseguramiento de la calidad

- **Tipo:** De apoyo
- **Justificación de la selección:** la confiabilidad de los certificados (`N-03`) depende de que el producto y los procesos cumplan lo planificado. La revisión cruzada entre integrantes es la evidencia de este proceso.
- **Entradas:** planes del proyecto, procesos definidos en esta página, productos de trabajo de cada integrante.
- **Actividades:** revisar los productos de trabajo (revisión cruzada entre integrantes); evaluar su conformidad con los procesos, la rúbrica y las normas; registrar las no conformidades y hacerles seguimiento hasta cerrarlas.
- **Salidas:** comentarios de revisión en los issues, commits de verificación en la wiki, no conformidades corregidas.
- **Recursos:** los 4 integrantes con una rotación de revisión definida, la rúbrica del curso, GitHub.

### Proceso: 6.2.2 Gestión de la infraestructura

- **Tipo:** De apoyo
- **Justificación de la selección:** la disponibilidad del 99,9 % (`RNF-03`) y la escalabilidad (`RNF-02`) exigen entornos en la nube para los microservicios. El proyecto, además, usa GitHub como infraestructura de trabajo.
- **Entradas:** RNF de disponibilidad, escalabilidad y rendimiento; arquitectura definida (6.4.4).
- **Actividades:** definir la infraestructura necesaria (entornos de desarrollo, pruebas y producción); establecerla; mantenerla y monitorear su disponibilidad.
- **Salidas:** entornos operativos, configuración de la infraestructura documentada.
- **Recursos:** proveedor de nube, GitHub (repositorio, Actions y Projects).

### 3.3 Procesos clave / misionales

> Estos procesos también se representan en [docs/mapa-procesos.md](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27/blob/main/docs/mapa-procesos.md), generado con el workflow de GitHub Actions. El orden y la relación entre ellos se definen en `04c-Modelo-Ciclo-Vida`.

### Proceso: 6.4.2 Definición de necesidades y requisitos de los interesados

- **Tipo:** Clave
- **Justificación de la selección:** es el origen de todo lo que se construye y el contenido del Paso 2. En ProCertify también absorbe la especificación de requisitos del software (6.4.3), porque los `[RF]` y `[RNF]` se redactan directamente como requisitos del software.
- **Entradas:** modelo verbal extendido (`01`), actores (`02b`), indicación del docente de modelar los servicios externos como interfaces y no como actores.
- **Actividades:** identificar a los interesados; definir las necesidades de negocio (`N-01` a `N-08`) y de los interesados (`NI-XX`); transformarlas en requisitos funcionales (historias de usuario con criterios de aceptación) y no funcionales (con métrica y umbral); definir los requisitos de interfaz; establecer la línea base.
- **Salidas:** páginas `02b` a `02e`, issues `[MOD]`, `[RF]` y `[RNF]`, vista *Registro de Requisitos*, línea base de requisitos.
- **Recursos:** formularios de issues del repositorio, GitHub Project, los 4 integrantes, el docente como representante del cliente.

### Proceso: 6.4.4 Definición de la arquitectura

- **Tipo:** Clave
- **Justificación de la selección:** la arquitectura de microservicios y la integración con seis interfaces externas (`RI-01` a `RI-06`) determinan si se cumplen los RNF de rendimiento, disponibilidad y escalabilidad.
- **Entradas:** línea base de requisitos, requisitos de interfaz (`02e`), restricciones tecnológicas (`04b`).
- **Actividades:** definir los microservicios a partir de los módulos `[MOD-00]` a `[MOD-10]`; definir cómo se comunican entre sí y con los servicios externos; evaluar las alternativas de arquitectura frente a los RNF (≤ 2 s de carga, ≤ 300 ms de sobrecarga antifraude, 99,9 % de disponibilidad).
- **Salidas:** descripción de la arquitectura, mapa de microservicios, definición de las interfaces con los servicios externos.
- **Recursos:** integrantes con rol técnico, herramienta de modelado de arquitectura.

### Proceso: 6.4.5 Definición del diseño

- **Tipo:** Clave
- **Justificación de la selección:** cada módulo necesita un diseño detallado antes de construirse, en especial los de mayor riesgo técnico: el examen adaptativo (`[MOD-04]`) y el antifraude (`[MOD-05]`).
- **Entradas:** descripción de la arquitectura, `[RF]` de cada módulo, RNF de usabilidad y accesibilidad.
- **Actividades:** diseñar cada microservicio; diseñar el modelo de datos SQL; diseñar la interfaz en React según WCAG AA (`RNF-10`) y la meta de usabilidad SUS ≥ 80 (`RNF-07`).
- **Salidas:** especificaciones de diseño por módulo, modelo de datos, prototipos de interfaz.
- **Recursos:** integrantes con rol técnico, herramientas de diseño y prototipado.

### Proceso: 6.4.7 Implementación

- **Tipo:** Clave
- **Justificación de la selección:** es el proceso que construye el software: microservicios en Java y Python, frontend en React y base de datos SQL.
- **Entradas:** especificaciones de diseño, historias de usuario con criterios de aceptación.
- **Actividades:** programar los microservicios, el frontend y la base de datos; hacer las pruebas unitarias; revisar el código respetando el límite de complejidad ciclomática (`RNF-12`).
- **Salidas:** componentes de software construidos, pruebas unitarias aprobadas.
- **Recursos:** equipo de desarrollo, repositorio en GitHub, entornos de desarrollo.

### Proceso: 6.4.8 Integración

- **Tipo:** Clave
- **Justificación de la selección:** ProCertify depende de seis interfaces externas (`RI-01` a `RI-06`) y de microservicios que deben funcionar como un solo sistema.
- **Entradas:** componentes construidos, definición de las interfaces, credenciales de los servicios adquiridos (6.1.1).
- **Actividades:** integrar los microservicios entre sí; conectarlos con los servicios externos; hacer las pruebas de integración, incluido el comportamiento ante fallas de un servicio externo; desplegar la versión integrada en el entorno de pruebas.
- **Salidas:** sistema integrado, informe de pruebas de integración.
- **Recursos:** entornos de pruebas (6.2.2), acceso a las APIs de los proveedores, equipo de desarrollo.

### Proceso: 6.4.9 Verificación

- **Tipo:** Clave
- **Justificación de la selección:** los requisitos de ProCertify son verificables: cada `[RF]` tiene criterios Dado/Cuando/Entonces y cada `[RNF]` una métrica con umbral.
- **Entradas:** sistema integrado, `[RF]` con criterios de aceptación, `[RNF]` con métrica y umbral.
- **Actividades:** planificar las pruebas; ejecutar las pruebas funcionales contra los criterios de aceptación; ejecutar las pruebas de rendimiento (≤ 2 s, ≤ 300 ms), seguridad (TLS 1.3, 2FA), accesibilidad (WCAG AA) y compatibilidad de navegadores; registrar y seguir los defectos.
- **Salidas:** informes de verificación, defectos registrados y corregidos, evidencia del cumplimiento de cada requisito.
- **Recursos:** equipo de pruebas, herramientas de pruebas funcionales y de carga, entorno de pruebas.

### Proceso: 6.4.11 Validación

- **Tipo:** Clave
- **Justificación de la selección:** el modelo verbal define cómo se acepta la beta: los interesados crean una cuenta de cada tipo de usuario y el 70 % de las historias de usuario deben estar resueltas.
- **Entradas:** sistema verificado, criterios de aceptación de la beta (`01`, sección 3), necesidades `N-XX` y `NI-XX`.
- **Actividades:** preparar la beta con usuarios selectos de cada tipo de actor; medir el porcentaje de historias de usuario resueltas; aplicar la encuesta SUS y la encuesta de satisfacción tras una hora de uso (`RF-04`); decidir con el cliente el visto bueno.
- **Salidas:** informe de validación de la beta, decisión de visto bueno, ajustes para la versión final.
- **Recursos:** usuarios selectos de los cinco actores, encuestas SUS y de satisfacción, entorno de la beta.

## 4. Diagrama del mapa de procesos

![Mapa de procesos de ProCertify](images/03a-mapa-procesos.png)

<details>
<summary>Código fuente del diagrama (Mermaid)</summary>

```mermaid
flowchart TB
    CLI(["Cliente e interesados<br/>Necesidades N-XX / NI-XX"])

    subgraph EST["PROCESOS ESTRATÉGICOS"]
        direction LR
        E1["6.1.2 Suministro"]
        E2["6.3.1 Planificación<br/>del proyecto"]
        E3["6.3.2 Evaluación y control<br/>del proyecto"]
        E4["6.3.4 Gestión de riesgos"]
        E1 ~~~ E2 ~~~ E3 ~~~ E4
    end

    subgraph CLA["PROCESOS CLAVE / MISIONALES"]
        direction LR
        C1["6.4.2 Definición de necesidades<br/>y requisitos de los interesados"] --> C2["6.4.4 Definición de<br/>la arquitectura"]
        C2 --> C3["6.4.5 Definición<br/>del diseño"]
        C3 --> C4["6.4.7 Implementación"]
        C4 --> C5["6.4.8 Integración"]
        C5 --> C6["6.4.9 Verificación"]
        C6 --> C7["6.4.11 Validación<br/>(beta)"]
    end

    subgraph APO["PROCESOS DE APOYO"]
        direction LR
        A1["6.1.1 Adquisición<br/>(IA, antifraude, pagos, 2FA, correo)"]
        A2["6.3.5 Gestión de<br/>la configuración"]
        A3["6.3.8 Aseguramiento<br/>de la calidad"]
        A4["6.2.2 Gestión de<br/>la infraestructura"]
        A1 ~~~ A2 ~~~ A3 ~~~ A4
    end

    SAT(["ProCertify validado y entregado<br/>Cliente satisfecho"])

    CLI ==> CLA
    CLA ==> SAT
    EST -- "Dirigen: plan, contrato, control y riesgos" --> CLA
    CLA <-- "Soportan: servicios externos, versiones, calidad e infraestructura" --> APO
    C6 -. "Defectos" .-> C4
    C7 -. "Ajustes" .-> C1

    classDef est fill:#dbeafe,stroke:#1d4ed8,color:#0f172a
    classDef cla fill:#dcfce7,stroke:#15803d,color:#0f172a
    classDef apo fill:#fef9c3,stroke:#a16207,color:#0f172a
    classDef ext fill:#f1f5f9,stroke:#475569,color:#0f172a
    class E1,E2,E3,E4 est
    class C1,C2,C3,C4,C5,C6,C7 cla
    class A1,A2,A3,A4 apo
    class CLI,SAT ext
    style EST fill:#eff6ff,stroke:#1d4ed8
    style CLA fill:#f0fdf4,stroke:#15803d
    style APO fill:#fefce8,stroke:#a16207
```

</details>
