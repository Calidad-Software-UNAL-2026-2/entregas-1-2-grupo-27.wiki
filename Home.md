# ProCertify (Grupo 27) — Entregas 1 y 2

Bienvenido a la wiki del proyecto **Sistema de Certificación Profesional "ProCertify"** (Calidad de Software 2026-2, UNAL Medellín). Usa el menú lateral ([[_Sidebar]]) para navegar entre la **Entrega 1** y la **Entrega 2**.

---

## Equipo y liderazgo de los ejercicios de *tailoring*

La rúbrica contempla cinco ejercicios evaluables de *tailoring* (ISO/IEC/IEEE 12207:2017 y CMMI) en los Pasos 5, 6 y 7, además de dos ejemplos resueltos que el curso entrega como referencia en los Pasos 2 y 4. Como el Grupo 27 tiene **cuatro integrantes**, cada persona lidera un ejercicio individual y el quinto (`T7-3`, `6.1.1 Adquisición`) se trabaja de forma conjunta bajo coordinación de `@saandrader19`.

| Ejercicio | Proceso / norma | Página | Responsable (usuario de GitHub) |
|---|---|---|---|
| T2 — Requisitos *(referencia)* | ISO 6.4.2 + CMMI `RD` + BABOK v3 | [[02a-Tailoring-Normativo-Requisitos]] | Material de referencia del curso |
| T4 — Planificación *(referencia)* | ISO 6.3.1 a) + CMMI `PP` | [[04a-Tailoring-Normativo-Planificacion-Proyecto]] | Material de referencia del curso |
| T5 — Paso 5: Gestión de riesgos | ISO 6.3.4 + CMMI `RSKM` | [[05a-Intro-Gestion-Riesgos]] | Samuel Andrade (`@saandrader19`) |
| T6 — Paso 6: Estimación, cronograma y presupuesto | ISO 6.3.1 b) + CMMI `PP` y `PMC` | [[06a-Intro-Estimacion]] | Juan Pablo Angel (`@jangelz-unal`) |
| T7-1 — Paso 7: Proceso crítico 1 | ISO 6.4.8 Integración + CMMI `PI` | [[07c-Proceso-Integracion]] | Danna Perez (`@pdanna632`) |
| T7-2 — Paso 7: Proceso crítico 2 | ISO 6.4.9 Verificación + CMMI `VE` | [[07d-Proceso-Verificacion]] | Samuel Gutierrez (`@sgutierrezbe`) |
| T7-3 — Paso 7: Proceso crítico 3 | ISO 6.1.1 Adquisición + CMMI `SAM` | [[07e-Proceso-Adquisicion]] | Trabajo conjunto — coordina Samuel Andrade (`@saandrader19`) |

---

## Entrega 1 — PMP inicial + Contrato

> Leyenda de estado: ✅ Disponible en la entrega.

| Paso | Contenido | Dónde vive | Estado |
|---|---|---|---|
| 1 | Extensión del modelo verbal | [[01-Extension-Modelo-Verbal]] | ✅ |
| 2 | Tailoring de requisitos *(referencia)* | [[02a-Tailoring-Normativo-Requisitos]] | — |
| 2 | Actores, necesidades de negocio e interesados y requisitos de interfaz | [[02b-Actores]], [[02c-Necesidades-Negocio]], [[02d-Necesidades-Interesados]], [[02e-Requisitos-Interfaz]] | ✅ |
| 2 | Módulos (`#1`–`#11`) y requisitos (`36 RF`, `18 RNF`, `#12`–`#65`) | Pestaña Issues + vista **Registro de Requisitos** del Project | ✅ |
| 3 | Caracterización del mapa de procesos (15 procesos 12207:2017) | [[03a-Mapa-Procesos-Caracterizacion]] | ✅ |
| 3 | Mapa de procesos clave (7 procesos) | [[03a-Mapa-Procesos-Caracterizacion]] (mapa de procesos) (generado por GitHub Actions) | ✅ |
| 4 | Tailoring de planificación *(referencia)* | [[04a-Tailoring-Normativo-Planificacion-Proyecto]] | — |
| 4 | Declaración de alcance, EDT (16 paquetes) y entregables | [[04b-Declaracion-Alcance]] | ✅ |
| 4 | Modelo de ciclo de vida (incremental, 2 incrementos) | [[04c-Modelo-Ciclo-Vida]] | ✅ |
| 5 | Introducción, tailoring T5 y narrativa de gestión de riesgos | [[05a-Intro-Gestion-Riesgos]] | ✅ |
| 5 | Registro de riesgos (`17` riesgos publicados como issues `#66` a `#82`) | Pestaña Issues + vista **Registro de Riesgos** del Project | ✅ |
| 6 | Introducción, tailoring T6 y estimación (FPA + Planning Poker) | [[06a-Intro-Estimacion]] | ✅ |
| 6 | Cronograma (4 Milestones M1–M4, 24 `[ACT]`, PERT/CPM) | Milestones + Issues + vista **Roadmap** del Project | ✅ |
| 6 | Presupuesto, reservas y curva S | [[06b-Presupuesto-Curva-S]] | ✅ |
| 7 | Aplicación normativa: identificación y selección de 3 procesos críticos | [[07a-Aplicacion-Normativa]] | ✅ |
| 7 | Caracterización de los procesos críticos *(molde: [[07b-Molde-Caracterizacion-Proceso]])* | [[07c-Proceso-Integracion]], [[07d-Proceso-Verificacion]], [[07e-Proceso-Adquisicion]] | ✅ |
| 8 | Plan de Gestión del Proyecto — PMP v1.0 (ISO/IEC/IEEE 16326:2009) | [[08a-PMP]] | ✅ |
| 8 | Contrato a precio fijo por hitos | [[08b-Contrato]] | ✅ |

---

## Entrega 2 — Plan de calidad + actualización del PMP

La Entrega 2 se trabaja en este mismo repositorio, en esta wiki y en el mismo Project. Las páginas nuevas llevan el prefijo `E2-` y están agrupadas bajo la sección **Entrega 2** del menú lateral.

> **El repositorio cambió de nombre: ahora es `entregas-1-2-grupo-27`,** porque aquí se trabajan las Entregas 1 y 2, que se califican juntas. Todo el contenido, los issues, la wiki y el Project siguen igual, y GitHub redirige el nombre anterior. Cada integrante debe actualizar su clon local con:
>
> ```
> git remote set-url origin https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27.git
> ```

| Paso | Contenido | Dónde vive | Estado |
|---|---|---|---|
| 1 | Selección de características de producto (ISO/IEC 25010:2011: 4 incluidas, 4 excluidas) | [[E2-01a-Seleccion-Caracteristicas]] | ✅ |
| 1 | Características y medidas de producto (`4 [CAR]` y `8 [MED]`, ISO/IEC 25023:2016) | Issues `#107 [CAR-01]`–`#116 [CAR-04]` y `#108 [MED-01]`–`#118 [MED-08]` + vista **Plan de Medición** del Project | ✅ |
| 2 | Escenarios de uso (`ESC-01`–`ESC-03`), selección y medidas de calidad en uso (ISO/IEC 25022:2016) | [[E2-02a-Calidad-En-Uso]] | ✅ |
| 3 | KPI de los 3 procesos críticos (`9` KPI) *(molde: [[E2-03a-Molde-KPI-Proceso]])* | [[E2-03b-KPI-Integracion]], [[E2-03c-KPI-Verificacion]], [[E2-03d-KPI-Adquisicion]] | ✅ |
| 4 | Ciclo PDCA simulado sobre `6.4.9 Verificación` (`KPI-VER-2`) + Ishikawa | [[E2-04a-Ciclo-PDCA]] | ✅ |
| 5 | Prácticas de mejora continua (2 técnicas y 1 de gestión, ligadas a los 9 KPI) | [[E2-05a-Practicas-Mejora-Continua]] | ✅ |
| 6 | PMP v2.0 actualizado con historial de revisiones *(el contrato [[08b-Contrato]] no se modifica)* | [[08a-PMP]] (la misma página de la Entrega 1) | ✅ |

**Paso 6 — historial de revisiones.** Al inicio de [[08a-PMP]] se incluye la tabla de versiones en lenguaje natural (primero el commit de v1.0 de Entrega 1 y luego el commit de v2.0 de Entrega 2):

| Versión | Fecha | Secciones que cambiaron | Por qué |
|---|---|---|---|
| 1.0 | 2026-12-14 | Versión inicial | Entrega 1 |
| 2.0 | 2026-12-14 | `5.1.2`; `5.2`–`5.3`; `5.4`, `5.4.2`, `5.4.4`, `5.4.5`; `5.5.2.2`–`5.5.2.4`; `5.6`, `5.6.1`–`5.6.6`; `5.8`, `5.8.4`–`5.8.9`; `5.10` | Integra E2, referencias y términos; PDCA, prácticas, herramientas y aceptación por medidas; calendario y capacidad (30 h simuladas sujetas a aprobación si se ejecuta el piloto); trazabilidad, controles y proveedores; CAR/MED, calidad en uso, KPI, compuerta RNF y cambios de Actuar en 07d; soportes, revisión cruzada y brechas. |

**Paso 6 — revisión cruzada.** Antes de consolidar cada versión del PMP, cada artefacto lo revisa un integrante distinto de quien lo elaboró (rotación en anillo: `@pdanna632` → `@saandrader19` → `@jangelz-unal` → `@sgutierrezbe` → `@pdanna632`). La evidencia queda como comentarios en los issues o commits de verificación en las páginas de la wiki.
