# Entrega 2 · Paso 4a — Ciclo PDCA

> **Declaración de simulación:** ProCertify aún no está construido ni en ejecución; por tanto, **todos los datos de este ciclo —defectos detectados y escapados, línea base, ejecución del piloto y nueva medición— son valores simulados** para ejercitar el mecanismo formal de mejora continua del proyecto (ciclo PDCA de Shewhart/Deming y área CMMI Nivel 5 **CAR — Análisis y resolución de causas de defectos/problemas**, Una introducción a CMMI, p. 43).

---

## 0. Disparo

- **Proceso crítico elegido y por qué:** **`6.4.9 Verificación`** (KPI definidos en [[E2-03c-KPI-Verificacion]]; caracterización de la Entrega 1 en [[07d-Proceso-Verificacion]]). Se elige este proceso por tres razones ligadas al dominio y al plan de ProCertify:
  1. Es el último filtro técnico antes de entregar el software a usuarios reales y al cliente en `6.4.11 Validación`, y comprueba los 36 RF y los 15 RNF técnicos directos (sobrecarga antifraude `<= 300 ms` en `#63 [RNF-16]`, pérdida máxima `<= 5 s` en `#65 [RNF-18]`, accesibilidad WCAG 2.1 nivel AA en `#32 [RNF-10]`, navegadores en `#33 [RNF-11]` y confidencialidad biométrica en `#64 [RNF-17]`).
  2. Sus dos actividades del cronograma pertenecen a la **ruta crítica con holgura = 0 días**: `#93 [ACT-11]` *Verificar beta y corregir defectos* (semanas 11–12, 320 h-persona) y `#102 [ACT-20]` *Verificar producto completo y regresión* (semanas 21–22, 280 h-persona).
  3. Sus controles —diseño de casos de prueba, revisiones por pares, automatización y criterios de salida— dependen al 100 % de prácticas internas que el equipo puede ajustar de inmediato entre la beta y el Incremento 2.
- **Momento del cronograma en que ocurre:** al cierre de **`#94 [ACT-12]` *Validar y aceptar la beta con interesados*** (hito **M3 — Beta aceptada**, semana 13, viernes 9 de abril de 2027), inmediatamente después de `#93 [ACT-11]` (semanas 11–12, 2027-03-22 a 2027-04-02) y antes de iniciar `#95 [ACT-13]` *Revisar beta y diseñar el Inc. 2* (semanas 14–15, 2027-04-12 a 2027-04-23).
- **KPI que cruzó su umbral de alerta:** **`KPI-VER-2` — Tasa de defectos escapados de verificación a validación** ([[E2-03c-KPI-Verificacion]]), calculado como `KPI-VER-2 = (D_val / (D_ver + D_val)) × 100 %`, complemento exacto de la Eficacia de Eliminación de Defectos (`DRE = 100 % − KPI-VER-2`; material del curso sobre Mejora Continua, diap. 49 y 55).
- **Qué pasó *(escenario simulado)*:** al finalizar `#93 [ACT-11]` (semana 12), el equipo había detectado y resuelto **`D_ver = 32`** defectos válidos en los siete módulos de la versión beta (`[MOD-01]`, `[MOD-02]`, `[MOD-04]`, `[MOD-05]`, `[MOD-06]`, `[MOD-07]` y `[MOD-08]`). Durante la semana 13 (`#94 [ACT-12]`), en las sesiones de validación con usuarios selectos de los cinco actores (candidatos, organismos, instituciones, empresas y administradores), emergieron **`D_val = 8`** defectos válidos adicionales dentro del alcance comprometido (excluyendo cambios de alcance y observaciones cosméticas), confirmados mediante doble firma entre `@sgutierrezbe` y `@pdanna632`:
  - **1 defecto de severidad crítica:** en Safari con permisos restrictivos (`#33 [RNF-11]`, `#70 [RSG-12]`) y un microcorte de red (`#68 [RSG-06]`), el autoguardado cada 5 s (`#57 [RF-31]`, `#65 [RNF-18]`) dejó sin persistir las dos últimas respuestas abiertas cuando coincidió con una solicitud aleatoria de gesto antifraude (`#61 [RF-35]`).
  - **4 defectos de severidad alta:** (a) las alertas de gestos físicos del antifraude carecían de equivalente textual sincronizado para lectores de pantalla (`#32 [RNF-10]`, `#73 [RSG-13]`); (b) con 35 candidatos simultáneos en la prueba piloto de examen, la transición entre preguntas con monitoreo activo subió a `460 ms` (`#63 [RNF-16]`, `#69 [RSG-08]`, `#79 [RSG-03]`); (c) al perder foco en Firefox tras una advertencia previa, el control de pestaña registró dos eventos fraudulentos en lugar de uno (`#60 [RF-34]`, `#62 [RF-36]`, `#67 [RSG-02]`); (d) una vista secundaria de consulta de registros antifraude en el panel administrativo no dejó traza en la bitácora de auditoría (`#64 [RNF-17]`, `#71 [RSG-09]`).
  - **3 defectos de severidad media:** (a) el flujo empresarial de verificación por QR desde teléfono móvil exigió 4 clics por una pantalla intermedia repetida (`#43 [RNF-13]`, `#41 [RF-18]`); (b) el correo de confirmación de programación mostró la hora en UTC y no en hora de Colombia (`#55 [RF-29]`, `RI-05`); (c) el filtro por dificultad del banco de preguntas omitió preguntas abiertas al combinarse con búsqueda por tema (`#46 [RF-21]`).
  - Aunque la beta obtuvo visto bueno condicional (`>= 70 %` de HU tras correcciones urgentes de contención), el nivel de escape activó el ciclo PDCA formal antes del Incremento 2, donde ingresan módulos sensibles como apelaciones (`[MOD-09]`) y pagos con pasarela externa (`[MOD-10]`, `#74 [RSG-15]`).
- **Valor observado del KPI (línea base del ciclo, simulado):** **`20,0 %`** (`D_ver = 32`, `D_val = 8`; total `40` defectos válidos; equivalente a **`DRE = 80,0 %`**), con **`1` defecto crítico**, **`4` altos** y **`3` medios** en validación.
- **Umbral de alerta del KPI:** **`> 15 %`** de defectos escapados (`DRE < 85 %`), **o `>= 1` defecto de severidad crítica** en validación (meta del KPI: `<= 10 %`, `DRE >= 90 %`). En la simulación se incumplen ambas condiciones.
- **Por qué se investiga:** el `15 %` es un **umbral de gestión**, no un límite estadístico de control. No hay serie histórica para estimar la variación natural ni para demostrar variación especial. El `20,0 %` incumple ese criterio y se presenta **1 escape crítico** con riesgo de pérdida de respuestas; esto activa la investigación por sí solo. Además, **6 de los 8 escapes** se relacionan con RNF y condiciones de borde, mientras la verificación se concentró en casos nominales. Ese patrón orienta una hipótesis de proceso que se contrasta con el piloto; no prueba causalidad ni permite afirmar cómo se distribuiría la variación común (Sesión 19 del curso (CMMI), diap. 41–42).

---

## 1. Planificar

### 1.1 Diagrama de Ishikawa

A partir del análisis de los 8 defectos escapados en la simulación de la beta (`#94 [ACT-12]`), se organizaron las causas posibles en cuatro categorías: **Personas**, **Proceso**, **Herramientas** y **Entorno / Insumos** (material del curso sobre Mejora Continua, diap. 23).

```mermaid
flowchart LR
    subgraph PER["Personas"]
        P1["Autor prueba sus propios módulos<br/>(sesgo hacia el camino feliz)"]
        P2["Poca práctica en pruebas de accesibilidad<br/>y en Safari / Firefox"]
        P3["Fatiga en el cierre de ACT-11<br/>por presión de ruta crítica"]
    end

    subgraph PRO["Proceso"]
        PR1["Revisión general sin lista de seis categorías<br/>ni compuerta previa por lote de RNF"]
        PR2["Cierre de ACT-11 validado solo con<br/>casos nominales, sin escenarios de fallo"]
        PR3["Casos de RNF redactados al final,<br/>dentro de la ventana de ACT-11"]
    end

    subgraph HER["Herramientas"]
        H1["Sin chequeos automáticos de WCAG<br/>ni matriz de navegadores en CI"]
        H2["Pruebas de carga corridas por separado<br/>del flujo examen + antifraude"]
    end

    subgraph ENT["Entorno / Insumos"]
        E1["Mocks de RI-01/02/05 con latencia<br/>ideal (menor a 20 ms) y sin fallos inyectados"]
        E2["Pruebas solo en red de pruebas estable,<br/>escritorio y sin lector de pantalla"]
    end

    PER --> EFF
    PRO --> EFF
    HER --> EFF
    ENT --> EFF

    EFF(["EFECTO (simulado)<br/>KPI-VER-2 = 20,0 % (umbral 15 %)<br/>8 defectos escapados a validación<br/>(1 crítico, 4 altos, 3 medios)"])

    classDef cat fill:#eff6ff,stroke:#1d4ed8,color:#0f172a
    classDef eff fill:#fee2e2,stroke:#b91c1c,color:#0f172a
    class P1,P2,P3,PR1,PR2,PR3,H1,H2,E1,E2 cat
    class EFF eff
```

![Ishikawa](images/E2-04a-ishikawa.png)

> Imagen de espina de pescado generada con el diagrama editable de esta página; reproduce las cuatro categorías y las diez causas del bloque Mermaid y la tabla.

| Categoría | Causa | Explicación |
|---|---|---|
| **Personas** | Sesgo del autor al diseñar y ejecutar las pruebas de su propio módulo | Bajo la presión de cerrar 27 RF antes de la semana 13, parte de las pruebas de verificación en `#93 [ACT-11]` las escribió y ejecutó el mismo desarrollador que construyó el módulo (p. ej., en `[MOD-04]`/`[MOD-05]`). Quien programa tiende a probar los caminos que ya previó en su código y pasa por alto secuencias anómalas como un microcorte simultáneo a un gesto antifraude. |
| **Personas** | Poca práctica en pruebas de accesibilidad (WCAG) y en navegadores distintos a Chromium | El equipo desarrolló y probó de manera habitual en Chrome/Chromium. Por falta de práctica con lectores de pantalla y con el modelo de permisos y foco de Safari y Firefox, no detectó la ausencia de texto alternativo en alertas de gestos (`#32 [RNF-10]`) ni la duplicación de eventos de pérdida de foco (`#67 [RSG-02]`). |
| **Personas** | Fatiga y compresión en los últimos tres días de `#93 [ACT-11]` | Como `#93 [ACT-11]` tiene holgura cero y absorbió retrabajo al corregir defectos funcionales tempranos, las verificaciones de RNF quedaron para los dos últimos días de la semana 12 y se ejecutaron con menor atención al detalle. |
| **Proceso** | Ausencia de lista obligatoria de seis categorías de RNF y de compuerta previa por lote (`VE SP 1.3` / `VE SG2`) | La versión v1.0 de [[07d-Proceso-Verificacion]] y del PMP contemplaba trazabilidad y revisión por pares general de código y casos RF/RNF. Faltaba exigir una lista de seis categorías (bordes de red, concurrencia, seguridad/auditoría, WCAG 2.1 nivel AA y navegadores, además de casos nominales) y registrar su aprobación como compuerta de entrada de cada lote. Ese control específico se pilota y se incorpora en v2.0 al Actuar; véase la nota de versiones de `07d`. |
| **Proceso** | Compuerta de salida de `#93 [ACT-11]` basada en casos nominales y no en escenarios negativos o de borde | Para aprobar el paso a `#94 [ACT-12]` se revisó el porcentaje de casos ejecutados en verde, sin verificar que cada RNF crítico tuviera al menos un caso negativo o de falla ejecutado (como microcortes, concurrencia real o rutas secundarias de consulta administrativa). |
| **Proceso** | Redacción tardía de los protocolos de prueba de RNF dentro de `#93 [ACT-11]` | Los casos de prueba no funcionales se escribieron cuando ya había abierto la ventana de verificación (semanas 11–12), en vez de diseñarse en paralelo a la construcción (`#88 [ACT-06]`–`#91 [ACT-09]`). Así faltó tiempo para refinar escenarios combinados antes de correrlos. |
| **Herramientas** | Falta de pruebas automáticas de accesibilidad y matriz multi-navegador en GitHub Actions | Las comprobaciones de `#32 [RNF-10]` y `#33 [RNF-11]` dependían de revisiones manuales puntuales. La CI carecía de una revisión de accesibilidad WCAG 2.1 nivel AA y de pruebas automatizadas con Selenium en Chromium, Firefox y Safari. Así, un ajuste tardío podía introducir regresiones de contraste, accesibilidad o compatibilidad sin disparar alertas. |
| **Herramientas** | Guiones de prueba de carga ejecutados de forma aislada y no sobre el flujo combinado | Los scripts de rendimiento midieron el tiempo de carga de vistas sueltas (`#23 [RNF-01]`), pero no simularon 35 o más candidatos simultáneos respondiendo preguntas mientras el módulo `[MOD-05]` enviaba capturas periódicas al agente antifraude (`#63 [RNF-16]`). |
| **Entorno / Insumos** | *Mocks* de servicios externos (`RI-01`, `RI-02`, `RI-05`) configurados con respuestas instantáneas e ideales | Los simuladores propios que el equipo usa en desarrollo y verificación respondían en `< 20 ms`, siempre con éxito y sin errores de tiempo de espera. Esa configuración interna ocultó la colisión entre la latencia de `RI-02`, el ciclo de autoguardado cada 5 s (`#65 [RNF-18]`) y la sobrecarga de `460 ms`. |
| **Entorno / Insumos** | Datos, red y dispositivos de prueba homogéneos | Toda la verificación de `#93 [ACT-11]` corrió en computadores de escritorio con red estable de baja latencia, en zona horaria configurada por defecto y sin dispositivos móviles ni lector de pantalla, dejando sin probar el flujo móvil de verificación QR (`#43 [RNF-13]`), la zona horaria de correos (`#55 [RF-29]`) y la lectura asistiva. |

### 1.2 Cinco porqués

Se selecciona la rama central del diagrama de Ishikawa que se propone para explicar **6 de los 8 defectos escapados (75 %)**: la **revisión general sin cobertura mínima de seis categorías ni compuerta previa por lote de RNF**, reforzada por la falta de automatización y de *mocks* con condiciones realistas (material del curso sobre Mejora Continua, diap. 24). Toda la cadena se mantiene dentro de lo que el equipo controla directamente (no se traslada la culpa a proveedores externos ni al cliente).

| # | ¿Por qué? | Respuesta |
|---|---|---|
| 1 | ¿Por qué escaparon 8 defectos válidos (`20,0 %`, incluido 1 crítico y 4 altos) de `6.4.9 Verificación` a `6.4.11 Validación` al cerrar la beta? | Porque 6 de los 8 defectos correspondían a RNF y condiciones de borde (autoguardado en Safari con microcorte, accesibilidad WCAG en alertas antifraude, latencia bajo concurrencia, pérdida de foco en Firefox, auditoría secundaria y verificación QR en móvil) que no se probaron durante `#93 [ACT-11]`. |
| 2 | ¿Por qué no se probaron esos escenarios de RNF y condiciones de borde durante `#93 [ACT-11]`? | Porque la batería de verificación de la beta contenía casi solo pruebas funcionales nominales («camino feliz») en Chromium con red de pruebas y *mocks* sin latencia; los casos negativos, de estrés, de accesibilidad y multi-navegador no estaban preparados ni automatizados al iniciar la semana 11. |
| 3 | ¿Por qué la batería de pruebas llegó a la semana 11 sin esos casos de RNF ni escenarios realistas? | Porque los casos de prueba los redactó el mismo desarrollador de cada módulo al final de la implementación (`#88 [ACT-06]`–`#91 [ACT-09]`) o ya dentro de `#93 [ACT-11]`, priorizando cerrar los criterios funcionales bajo la presión de las dos semanas sin holgura. |
| 4 | ¿Por qué el autor de cada módulo redactó pruebas enfocadas solo en el camino feliz sin que el equipo detectara a tiempo los vacíos de RNF y bordes? | Porque la revisión por pares general prevista en v1.0 no usaba una lista obligatoria de seis categorías ni una compuerta de aprobación de cobertura por lote; podía revisar casos nominales sin detectar categorías de RNF omitidas. |
| 5 | ¿Por qué la revisión general no aseguraba esas categorías ni bloqueaba lotes incompletos? | **Causa raíz controlable por el equipo:** la definición v1.0 de `6.4.9 Verificación` ([[07d-Proceso-Verificacion]]) y del PMP ([[08a-PMP]]) dejaba la revisión por pares en un nivel general: no operacionalizaba cobertura mínima de seis categorías de RNF, aprobación registrada por lote antes de ejecutar ni comprobaciones automáticas de accesibilidad/navegadores con *mocks* realistas. Actuar transforma esa revisión general en una compuerta verificable en v2.0; no se afirma que v1.0 careciera de revisión por pares. |

### 1.3 Hipótesis de causa raíz

La causa raíz seleccionada agrupa el vacío de **proceso** identificado en el quinto porqué (falta de lista obligatoria de seis categorías y de compuerta registrada por lote, sobre la revisión por pares general de v1.0) con las dos causas habilitadoras de **herramientas** y **entorno** que el equipo también controla directamente (ausencia de comprobaciones automáticas de WCAG y navegadores en CI, y *mocks* internos sin latencia ni fallos simulados). Se agrupan porque corregir solo el diseño manual de casos en papel seguiría dejando expuesta la ejecución de `#102 [ACT-20]` a la presión de la ruta crítica si las comprobaciones repetitivas de accesibilidad, navegadores y degradación de red no quedan automatizadas.

> **Hipótesis comprobable:** si antes de verificar cada módulo del Incremento 2 el equipo **(1)** diseña los casos funcionales y de RNF durante la fase de implementación usando una lista de chequeo obligatoria de seis categorías (nominal, bordes/red/tamaño límite, concurrencia y *mocks* con latencia/errores, seguridad/auditoría, WCAG 2.1 nivel AA y matriz Chromium/Firefox/Safari/móvil), **(2)** exige revisión por pares registrada de esos casos por un integrante distinto al autor antes de ejecutar (`VE SG2`), y **(3)** automatiza en GitHub Actions las comprobaciones automatizables de accesibilidad WCAG 2.1 nivel AA y las pruebas de flujo en navegador con Selenium con perfiles de red degradada, **entonces** la tasa de defectos escapados de verificación a validación (`KPI-VER-2`) bajará de la línea base simulada de **`20,0 %`** (`DRE = 80,0 %`) hasta cumplir la meta **`<= 10,0 %`** (`DRE >= 90,0 %`), con **`0` defectos de severidad crítica** escapados.

### 1.4 Plan de acción

Las acciones se distribuyen con base en la hoja de cálculo adjunta del cronograma. La holgura de una actividad no libera automáticamente a sus integrantes: `@sgutierrezbe` ocupa `160 h / 20 días = 8 h/día` en `#100 [ACT-18]` (26-abr–21-may). Por eso el piloto lo verifica `@saandrader19`, sin asignación fuente en semanas 16–19; Danna valida cuando termina `#99 [ACT-17]` el 19 de mayo. Los siguientes valores son **esfuerzos simulados y su distribución por actividad**, no una modificación del cronograma fuente ni de sus `3352 h`:

| Acción | Responsable y esfuerzo simulado | Plazo |
|---|---|---|
| **A1. Preparar lista RF/RNF de seis categorías:** criterios Dado/Cuando/Entonces; bordes/red/archivos (`< 100 MB`); concurrencia y *mocks* con latencia/timeout; seguridad/permisos/auditoría; WCAG 2.1 nivel AA; Chromium/Firefox/Safari/móvil. Versionar la plantilla para el piloto. | `@sgutierrezbe`: **4 h incluidas en sus 20 h de `#95 [ACT-13]`** (16 h restantes para diseño/revisión beta). | Semana 14, 12–16 de abril. |
| **A2. Pilotar la lista y la compuerta por lote:** Juan Pablo redacta los casos; un par distinto revisa cobertura y deja aprobación antes de ejecutar. Samuel G. coordina únicamente durante la preparación de `#95 [ACT-13]`. | `@jangelz-unal`: diseño de casos dentro de `#98 [ACT-16]`; `@saandrader19`: **4,5 h** de revisión, incluidas en las 24 h de A4. | Diseño semanas 16–18; revisión el 7 de mayo (semana 17). |
| **A3. Configurar CI reforzada:** revisión de accesibilidad WCAG 2.1 nivel AA, pruebas en navegador con Selenium y perfiles de *mocks* con latencias de `200–600 ms`, microcortes y errores. | `@pdanna632`: **6 h de automatización + 4 h de infraestructura = 10 h de `#97 [ACT-15]`**; `@saandrader19`: **6 h** de preparación de perfiles, dentro de sus 20 h de `#95 [ACT-13]` (14 h restantes para diseño/revisión beta). | Semana 14, 12–16 de abril, sin consumir horas adicionales al paquete `#97 [ACT-15]`. |
| **A4. Ejecutar verificación y validación piloto de `[MOD-03]`:** registrar evidencia, corregir y re-verificar; observar usuarios y clasificar escapes. | `@saandrader19`: **24 h de verificación** (4,5 revisión + 16,5 ejecución ordinaria + 3 retrabajo) y **2 h de clasificación/validación**; `@pdanna632`: **4 h de validación**, 2 h/día el 20–21 de mayo. Doble firma del piloto: Samuel A. y Danna. | Verificación 12–17 de mayo; validación 20–21 de mayo, semana 19, dentro de los 5 días de holgura de `#98 [ACT-16]`, antes de `#101 [ACT-19]` el 24 de mayo. |

**Encaje de capacidad y horas:** las 120 h fuente de Juan Pablo en `#98 [ACT-16]` se desagregan en **100 h de construcción/diseño de casos hasta el 12 de mayo, 16 h de corrección inicial el 13–14 y 4 h de corrección del escape el 21**; suman 120 h y ninguna jornada supera 8 h. Samuel A. dedica 4,5 h el 7 de mayo, 5,5 h/día el 12–14, 3 h el 17 y 1 h/día el 20–21: **26 h** sobre capacidad libre en la fuente. Danna tiene 50 h de `#95 [ACT-13]` en semanas 14–15 más 10 h de `#97 [ACT-15]` en semana 14 (60 h ≤ 80 h disponibles); su validación empieza después de las 140 h de `#99 [ACT-17]`. Samuel G. no ejecuta ni firma el piloto en semanas 16–19. Las 26 h nuevas de Samuel A. y las 4 h nuevas de Danna son una **necesidad adicional simulada de 30 h** a registrar en el control de cambios, sin cargarlas ficticiamente a `#98 [ACT-16]` ni a `#102 [ACT-20]`. Hay capacidad de calendario para este escenario; la incorporación presupuestal de esas 30 h debe aprobarse antes de una ejecución real. Así se sustenta la factibilidad temporal del piloto, sin afirmar que la holgura financia trabajo ni modificar la línea base fuente.

- **Valor del KPI que se espera alcanzar:** **`KPI-VER-2 <= 10,0 %`** (equivalente a **`DRE >= 90,0 %`**) y **`0` defectos de severidad crítica** en la validación piloto de `[MOD-03]`, manteniendo `KPI-VER-1 >= 95 %` (`100 %` en casos críticos) y `KPI-VER-3 <= 15 %` para evitar que el ajuste desborde el esfuerzo de verificación.

---

## 2. Hacer

> *Nota:* esta sección narra la **ejecución simulada** del piloto a pequeña escala sobre el primer módulo del Incremento 2 (`[MOD-03]` Material de estudio), antes de desplegar el cambio a `[MOD-09]`, `[MOD-10]` y a la verificación integral `#102 [ACT-20]`.

**Por qué se eligió `[MOD-03]` Material de estudio (`#98 [ACT-16]`) como piloto:** en el cronograma PERT/CPM, `#98 [ACT-16]` (semanas 16–18, 2027-04-26 a 2027-05-14) es el primer módulo del Incremento 2 en finalizar construcción —cinco días hábiles antes de `#101 [ACT-19]`— y cuenta con **holgura = 5 días** (a diferencia de `#100 [ACT-18]` `[MOD-10]` pagos, que tiene holgura cero). Además, cubre requisitos representativos de los fallos de la beta: carga y control de acceso a material (`#48 [RF-23]`, `#49 [RF-24]`, `#52 [RF-26]`), rechazo en `< 2 s` de archivos `>= 100 MB` (`#50 [RNF-15]`), tiempo de carga `<= 2 s` (`#23 [RNF-01]`), accesibilidad WCAG 2.1 nivel AA (`#32 [RNF-10]`) y compatibilidad entre navegadores (`#33 [RNF-11]`). Probar primero aquí reduce el impacto si el ajuste necesita calibración (material del curso sobre Mejora Continua, diap. 15).

**Desarrollo del piloto *(simulado)*:**

1. **Preparación de insumos y CI (semanas 14–15, `#95 [ACT-13]` y `#97 [ACT-15]`):** `@sgutierrezbe` preparó la lista de chequeo en 4 h de `#95 [ACT-13]`, `@saandrader19` preparó los perfiles en 6 h de `#95 [ACT-13]` y `@pdanna632` configuró en GitHub Actions, con las 6 h de automatización de `#97 [ACT-15]`, las comprobaciones automáticas de accesibilidad WCAG 2.1 nivel AA y las pruebas con Selenium (Chromium, Firefox y Safari) y los perfiles de *mocks* con latencia y microcortes de red.
2. **Diseño y revisión por pares de casos de prueba (semanas 16–17, `#98 [ACT-16]`):** mientras construía `[MOD-03]`, `@jangelz-unal` redactó 18 casos iniciales de prueba RF/RNF. En semana 17, `@saandrader19` revisó esos casos contra la lista de chequeo de A1 y detectó **4 vacíos antes de ejecutar**: faltaba probar un archivo exacto de `100,0 MB` sobre conexión degradada, un archivo ejecutable renombrado con extensión `.pdf`, el contraste WCAG 2.1 nivel AA de los mensajes de error de carga y la cancelación de subida en Safari. Se incorporaron los cuatro casos (22 en total), quedando el `100 %` revisado por pares; `KPI-VER-1` se calcula después de ejecutarlos con evidencia.
3. **Verificación reforzada del módulo (12–17 de mayo, semanas 18–19):** `@saandrader19` ejecutó la suite automática en CI y los 22 casos revisados con evidencia (`KPI-VER-1 = 22/22 × 100 % = 100 %`). Se detectaron **`D_ver = 11` defectos válidos** (1 crítico de control de acceso que permitía descargar material asociado a una certificación sin permiso; 3 altos: rechazo de archivo de `100 MB` en `3,8 s > 2 s`, contraste insuficiente en alertas de error y fallo de cancelación de subida en Safari; 5 medios y 2 bajos), corregidos inicialmente por Juan Pablo el 13–14 de mayo y re-verificados por Samuel A. hasta el 17 de mayo, sin asignar ese trabajo a Samuel G.
4. **Validación piloto (20–21 de mayo, semana 19, dentro de la holgura de `#98 [ACT-16]` y después de `#99 [ACT-17]`):** `@pdanna632` condujo una sesión breve con 2 operadores de instituciones educativas y 3 candidatos para cargar, editar, consultar y descargar material en distintos formatos y navegadores. Al cierre, `@saandrader19` y `@pdanna632` clasificaron los hallazgos con doble firma y confirmaron **`D_val = 1` defecto válido escapado** (severidad media); Juan Pablo lo corrigió en las 4 h reservadas del 21 de mayo.

**Cohorte y esfuerzo observados (simulados):** `PIL-MOD03` usa exclusivamente los 22 casos y los IDs detectados en sus ventanas propias, según [[E2-03c-KPI-Verificacion]] §4.3. `H_verif_total = 24 h` y `H_retrabajo = 3 h` (1 h de corrección de una regresión de permisos y 2 h de re-verificación, a cargo de Samuel A.; el defecto conserva su ID) → **`KPI-VER-3 = 3/24 × 100 = 12,5 %`**, bajo la meta de `15 %`. Las 4,5 h de revisión son parte del total, no retrabajo. No se incluyen las 20 h de corrección inicial/de escape de Juan Pablo, CI ni validación. Los 12 IDs del piloto se conservan como antecedente y no se vuelven a sumar a la cohorte integral `#102 [ACT-20]` → `#104 [ACT-22]`; sus recurrencias mantienen ID e imputan horas de retrabajo.

**Desviaciones ocurridas durante el piloto *(simuladas)*:**

1. **Alargamiento inicial del pipeline de CI:** correr la matriz completa de los tres navegadores con Selenium junto con las comprobaciones de accesibilidad en cada *push* elevó el tiempo de CI de 4 a 13 minutos, frenando el ritmo de trabajo en `#99 [ACT-17]` y `#100 [ACT-18]`. Se corrigió sobre la marcha dejando la comprobación rápida de accesibilidad en Chromium en cada Pull Request y la matriz completa (Chromium, Firefox y Safari con perfiles de red degradada) en cada *merge* a `develop` y en corrida nocturna.
2. **Mayor esfuerzo inicial de revisión por pares:** revisar los 22 casos de `[MOD-03]` con la lista nueva tomó `4,5` horas-persona frente a las `3,0` horas estimadas, debido a la curva de aprendizaje de la lista de seis categorías. El equipo anotó ese tiempo para planificar con realismo la revisión de `[MOD-09]` y `[MOD-10]`.
3. **Caso multimedia no contemplado en la lista inicial (`D_val = 1`):** aunque la lista cubrió el rechazo del archivo de `100 MB`, no contemplaba el arranque de reproducción de archivos permitidos cercanos al límite; un video MP4 de `92 MB` con metadatos al final del archivo tardó `3,4 s` en abrir vista previa en Safari.

---

## 3. Verificar

> *Nota:* todos los datos numéricos de esta sección corresponden a **valores simulados** para contrastar el piloto frente a la línea base de la beta y la meta de `KPI-VER-2`.

| Línea base *(simulada, beta sem 13, `#94 [ACT-12]`)* | Meta ([[E2-03c-KPI-Verificacion]]) | Valor nuevo *(simulado, piloto `[MOD-03]` sem 18–19)* |
|---|---|---|
| **`20,0 %`** (`D_ver = 32`, `D_val = 8`; `DRE = 80,0 %`; 1 crítico, 4 altos, 3 medios) | **`<= 10,0 %`** (`DRE >= 90,0 %`; `0` defectos críticos) | **`8,3 %`** (`D_ver = 11`, `D_val = 1`; `DRE = 91,7 %`; `0` críticos, `0` altos, 1 medio) |

**Desglose por severidad y control de Goodhart *(valores simulados; conteos ordinales sin promediar, Sesión 13 del curso (GQM), diap. 48)*:**

| Corte *(simulado)* | `D_ver` (Crít / Alt / Med / Baj) | `D_val` (Crít / Alt / Med / Baj) | `KPI-VER-2` | `DRE` | Control anti-Goodhart |
|---|---|---|---|---|---|
| Línea base — Beta (`#94 [ACT-12]`, sem 13) | 32 (2 / 9 / 14 / 7) | 8 (1 / 4 / 3 / 0) | `20,0 %` | `80,0 %` | Doble firma `@sgutierrezbe` + `@pdanna632`; 6/8 escapados fueron RNF/bordes |
| Piloto — `[MOD-03]` (`#98 [ACT-16]`, sem 18–19) | 11 (1 / 3 / 5 / 2) | 1 (0 / 0 / 1 / 0) | `8,3 %` | `91,7 %` | Sin inflar cosméticos en `D_ver` (9 de 11 fueron críticos/altos/medios); `KPI-VER-1 = 100 %`; `KPI-VER-3 = 3/24 h = 12,5 %` (`<= 15 %`); cohorte independiente |

- **Comparación con la línea base y con la meta:**
  - **Frente a la línea base simulada (`20,0 %`):** la tasa de defectos escapados cayó en **11,7 puntos porcentuales** (de `20,0 %` a `8,3 %`), mientras la `DRE` subió en la misma magnitud (de `80,0 %` a `91,7 %`). En severidad, los escapes críticos y altos pasaron de **5** (1 crítico + 4 altos) a **0**.
  - **Frente a la meta (`<= 10,0 %` y `0` críticos):** el piloto **cumple la meta** (`8,3 % <= 10,0 %`, `DRE = 91,7 % >= 90,0 %` y `0` defectos críticos).
  - **Cautela por tamaño de muestra:** como el piloto abarcó un único módulo (`n = 12` defectos válidos), un defecto escapado adicional habría elevado la tasa a `15,4 %`. Por eso el resultado se interpreta como evidencia favorable para estandarizar de inmediato en el resto del Incremento 2, pero su sostenimiento debe confirmarse en la muestra completa del cierre (`#102 [ACT-20]` → `#104 [ACT-22]`).
- **¿Se confirma la hipótesis?** **El resultado simulado es compatible con la hipótesis y permite ensayar su estandarización, sin demostrar causalidad.** La lista de chequeo de seis categorías, la revisión por pares previa de casos de prueba y la automatización en CI atraparon dentro de `6.4.9` los defectos de permisos, tamaño límite `< 100 MB`, contraste WCAG y compatibilidad en Safari que en la beta habían escapado hasta `6.4.11`. Los dos roces encontrados en el piloto (duración del pipeline de CI y prueba de reproducción de videos grandes) se resuelven con ajustes menores al estandarizar.

---

## 4. Actuar

**Como la mejora simulada cumple la meta (`8,3 % <= 10,0 %` y `0` defectos críticos) y aborda la causa raíz propuesta**, el equipo **estandariza el procedimiento** antes de la verificación integral de `[MOD-09]`, `[MOD-10]` y la regresión en `#102 [ACT-20]` (*Verificar producto completo y regresión*, semanas 21–22). Esa estandarización opera como «cuña» (material del curso sobre Mejora Continua, diap. 17) para evitar que el proceso retroceda bajo la presión del cierre.

| Artefacto (definición del proceso de la Entrega 1, sección del PMP, plantilla o práctica del equipo) | Cambio que se estandariza |
|---|---|
| **[[07d-Proceso-Verificacion]] v1.0 → v2.0** *(v1.0: revisión por pares general; v2.0: lista de seis categorías y compuerta previa por lote, formalizadas al Actuar; Entrega 1, Paso 7 — §2 ISO 12207 `6.4.9.3 a)/b)/c)` y §3 CMMI `VE SP 1.3`, `VE SG2`; Una introducción a CMMI, p. 27)* | 1. **Cambio frente a v1.0:** se conserva la revisión general ya definida y se añaden la lista obligatoria y su compuerta, sin atribuir a v1.0 estos controles específicos.<br>**Entrada obligatoria anticipada (`6.4.9.3 a)` / `VE SP 1.3`):** se conservan los casos redactados durante `6.4.7 Implementación` (semanas 16–19 para `[MOD-09]` y `[MOD-10]`) y, tras el cierre del piloto el 21 de mayo, se completa su cobertura antes de `#102 [ACT-20]` usando la lista de chequeo de 6 categorías (actualizada a v1.1 con el ítem de archivos multimedia pesados cercanos a `100 MB` surgido del piloto).<br>2. **Compuerta de revisión por pares (`VE SP 2.1`–`SP 2.3`):** ningún lote de casos de RNF entra a `#102 [ACT-20]` sin revisión aprobada en GitHub por un par distinto al autor del módulo.<br>3. **Ejecución automatizada (`6.4.9.3 b)`):** se exige resultado satisfactorio de las comprobaciones automáticas de accesibilidad (PR) y de las pruebas con Selenium (Chromium, Firefox y Safari) con *mocks* que simulan latencia y errores (`develop` y nocturna) como criterio formal de salida de `6.4.9`. |
| **[[08a-PMP]] v2.0** *(ISO/IEC/IEEE 16326:2009 — Cláusulas `5.4.2`, `5.4.4`, `5.8.7`, `5.8.8`, `5.8.9` e Historial de revisiones)* | - **`5.4.2` *Plan de mejora de procesos*:** formaliza el ciclo PDCA (CMMI `CAR`) disparado por los umbrales de KPI de `E2-03b/c/d`, registra la estandarización surgida de este ciclo y enlaza las tres prácticas continuas de [[E2-05a-Practicas-Mejora-Continua]].<br>- **`5.4.4` *Métodos, herramientas y técnicas*:** incorpora revisión de accesibilidad WCAG 2.1 nivel AA, pruebas en navegador con Selenium y perfiles de *mocks* con latencia/fallos al conjunto oficial de herramientas, con política escalonada (PR vs. `develop`/nocturna) para no superar ~5 min por PR.<br>- **`5.8.7` *Medición* y `5.8.9` *Verificación y validación*:** integra `KPI-VER-1`, `KPI-VER-2` (con doble firma `@sgutierrezbe`/`@pdanna632` en cortes integrales y `@saandrader19`/`@pdanna632` en el piloto) y `KPI-VER-3`, fija la compuerta de lista de chequeo + revisión por pares antes de `#102 [ACT-20]` y añade la verificación de cierre de este cambio en `#104 [ACT-22]`.<br>- **`5.8.8` *Revisiones y auditorías*:** programa en el calendario del Incremento 2 las revisiones por pares de casos RNF de `[MOD-09]` y `[MOD-10]` (`4–5 h` estimadas por módulo según lo medido en el piloto) bajo auditoría de `6.3.8 Aseguramiento de la calidad`.<br>- **Historial de revisiones (*Front matter*):** documenta la transición `v1.0 → v2.0` detallando estas actualizaciones. |
| **[Lista de chequeo de verificación RF/RNF v1.1](#lista-de-chequeo-de-verificación-rfrnf-v11)** | Se consolida la lista de 6 categorías con dos adiciones obligatorias para el resto del Incremento 2: (a) comprobación de arranque/vista previa en archivos multimedia cercanos al tope de `100 MB` (lección directa del piloto `[MOD-03]`); (b) bloque específico de pruebas de que una confirmación repetida genera un solo cobro y una sola dispersión, conciliación de comisiones (`#74 [RSG-15]`) y confidencialidad de evidencias en apelaciones (`#64 [RNF-17]`) para `[MOD-10]` y `[MOD-09]`. |
| **Prácticas continuas del equipo ([[E2-05a-Practicas-Mejora-Continua]])** | La **revisión por pares de código y de casos de prueba de RNF** (técnica → `6.4.9`) queda instaurada como hábito permanente con rotación en anillo cerrado, reforzada por la **integración continua con pruebas de integración contra la especificación de la interfaz y regresión** (`6.4.8`) y monitoreada en la **revisión quincenal basada en KPI** (`6.1.1` / `6.3.2`). |

**Lección operativa del piloto y criterio para un eventual siguiente ciclo:**

Aunque el piloto alcanzó la meta y permitió estandarizar, la muestra fue pequeña (`n = 12`) y dejó dos aprendizajes concretos:

- **Lección aprendida:** automatizar la matriz multi-navegador en cada *push* ralentiza innecesariamente el desarrollo; separarla en dos niveles (chequeo rápido en PR + matriz completa en `develop`/nocturna) mantiene el control sin afectar la velocidad. Además, la lista de chequeo debe cubrir archivos y transacciones cerca de los límites operativos, y no limitarse a probar valores fuera de rango.
- **Siguiente ciclo propuesto (condicional al cierre de `#104 [ACT-22]`, semana 25):** al finalizar la validación de la versión final (`#104 [ACT-22]`), el equipo volverá a medir `KPI-VER-2` sobre la muestra completa de los 10 módulos. Si el indicador volviera a superar `15 %` o apareciera cualquier defecto crítico en validación, se abrirá un **Ciclo PDCA #2** enfocado en auditar la trazabilidad entre reglas financieras/legales (comisiones, dispersiones y cadena de custodia de evidencias) y el diseño de escenarios de regresión end-to-end.

> Fuente: ISO/IEC/IEEE 12207:2017(E), *Systems and software engineering — Software life cycle processes*, texto oficial en inglés; las traducciones al español son del equipo. (6.1.1, pp. 24–26; 6.3.2, pp. 40–43; 6.3.8, pp. 53–56; 6.4.7, pp. 75–79; 6.4.8, pp. 79–82; 6.4.9, pp. 82–85; 6.4.11, pp. 89–92).

### Lista de chequeo de verificación RF/RNF v1.1

Por cada lote se registran módulo, incremento, autor, revisor, fecha y enlace a los casos. El revisor marca cada categoría cuando comprueba la evidencia correspondiente y registra en GitHub la aprobación del lote antes de ejecutarlo.

- [ ] Casos nominales con criterios Dado/Cuando/Entonces y trazabilidad a sus RF y RNF.
- [ ] Casos de borde con red degradada, rechazo desde 100 MB y vista previa de multimedia permitida cercana a ese límite.
- [ ] Pruebas de concurrencia y sobrecarga del examen, con simulación de latencia y fallos de servicios.
- [ ] Pruebas de permisos y bitácora, confidencialidad de apelaciones y, cuando corresponda, conciliación de comisiones y confirmaciones repetidas que produzcan un solo cobro y una sola dispersión.
- [ ] Comprobaciones de WCAG 2.1 nivel AA, navegación por teclado, lector de pantalla y equivalentes textuales.
- [ ] Casos aplicables ejecutables en Chromium, Firefox, Safari y dispositivos móviles.
