# Paso 6.4 — Presupuesto y Curva S

Autor y publicador: Samuel Gutierrez (@sgutierrezbe). Revisor: Juan Pablo Angel (@jangelz-unal). Fecha de estimación 11-dic-2026. Valores en pesos colombianos (COP).

## Reservas

El costo se construye de abajo hacia arriba a partir de las horas por persona de la hoja de cálculo adjunta del cronograma. Cada paquete se cobra según su función predominante; el responsable coordina, pero no ejecuta todas sus horas. La FPA distribuye 3.363 h por proporción de puntos de función (2.280 h en el Incremento 1 y 1.083 h en el Incremento 2), mientras el cronograma asigna 1.920 h hasta la beta y 1.432 h después porque el Incremento 2 concentra más trabajo de integración, verificación y cierre del que refleja ese reparto proporcional. Las 24 actividades suman 3.352 h, una diferencia de 11 h (0,3 %) que cubre la reserva de contingencia asociada a `#75 [RSG-05]`. Se agregan nube, APIs y la provisión de garantía.

### Tarifas y costos estimados

Las tarifas del presupuesto son supuestos de la oferta y reflejan la especialización de cada rol. Incluyen remuneración, cargas, equipo de trabajo, herramientas y administración ordinaria. No son salarios medidos, tarifas de mercado verificadas ni cotizaciones. La tarifa del rol se aplica por igual a las personas que intervienen en el paquete. El cálculo excluye IVA adicional y retenciones. El tratamiento tributario se define antes de la firma.

| Rol | Horas ACT | Tarifa COP/h | Subtotal COP | Base del supuesto |
|---|---:|---:|---:|---|
| Gestión y análisis | 220 | 55.000 | 12.100.000 | Coordinación, requisitos y control; tarifa interna integral supuesta. |
| Arquitectura y diseño | 510 | 65.000 | 33.150.000 | Decisiones de datos/interfaces y revisión técnica especializada. |
| Desarrollo e integración | 1480 | 60.000 | 88.800.000 | Java/Python/React, conectores y pruebas de desarrollo. |
| Verificación y validación | 800 | 50.000 | 40.000.000 | Preparación/ejecución de pruebas y acompañamiento al cliente. |
| Infraestructura | 40 | 60.000 | 2.400.000 | Nube, CI, restauración y configuración. |
| Documentación y cierre | 302 | 50.000 | 15.100.000 | Manuales, transferencia y formalización de la entrega. |

| Concepto adicional | Cantidad | Tarifa COP/unidad | Subtotal COP | Supuesto |
|---|---:|---:|---:|---|
| Nube desarrollo y beta | 3 mes | 450.000 | 1.350.000 | Cómputo web/API, SQL y almacenamiento administrados de pruebas. |
| Nube Inc. 2 y regresión | 3 mes | 650.000 | 1.950.000 | Mayor entorno de integración, datos y pruebas de carga. |
| Observabilidad y respaldos | 6 mes | 100.000 | 600.000 | Retención de logs, alertas y respaldo aislado; sin duplicar nube base. |
| Dominio y DNS | 1 paquete | 100.000 | 100.000 | Certificados TLS sin licencia adicional; dominio/DNS provisionados. |
| Garantía: corrección | 80 hora | 60.000 | 4.800.000 | Provisión a M4; ejecución posterior durante 90 días, sin ampliar alcance. |
| Garantía: pruebas y monitoreo | 40 hora | 50.000 | 2.000.000 | Reproducir defectos y verificar correcciones durante los 90 días con apoyo de los registros de operación del cliente. |
| Garantía: atención y coordinación | 8 hora | 55.000 | 440.000 | Recepción, clasificación y seguimiento de incidentes. |
| Garantía: entorno aislado | 3 mes | 150.000 | 450.000 | Reproducción y monitoreo: nube y consumo de API de prueba; no operación productiva. |

La garantía contractual de 90 días calendario incluye **128 h** (80 de corrección, 40 de pruebas/monitoreo y 8 de atención), más tres meses de entorno aislado. Se provisiona el costo completo al llegar a M4; su ejecución ocurre después del cierre y no amplía las 3352 h ni las 26 semanas del desarrollo. Como supuesto de disponibilidad se reservan 32 h posteriores por integrante: 812/892/894/882 h en total al sumar desarrollo y garantía. Esas horas no son un límite de atención al cliente: el proveedor conserva la obligación contractual y asume el exceso. La operación productiva y su consumo regular los paga el cliente.

### Consumo de APIs por examen (RSG-10)

Se presupuestan 600 exámenes completos equivalentes: 300 de pruebas del Inc. 1, 100 de beta y 200 de regresión del Inc. 2. Los reintentos ordinarios deben caber en estos equivalentes. Por examen se suponen 10 respuestas abiertas y 90 minutos de video, cobrados completos de forma conservadora; no se confunde la captura cada 10–30 minutos con el tiempo que facture el proveedor. Tarifas supuestas: RI-01 a COP 250 por respuesta y RI-02 a COP 20 por minuto. Estas tarifas son supuestos. Los costos se recalcularán con las cotizaciones, las unidades de cobro y el volumen acordado antes de contratar.

| Fase | Exámenes | RI-01: respuestas × COP/respuesta | RI-01 COP/examen | RI-02: min × COP/min | RI-02 COP/examen | Total COP/examen | Costo fase COP |
|---|---:|---|---:|---|---:|---:|---:|
| Pruebas Inc. 1 | 300 | 10 × 250 | 2.500 | 90 × 20 | 1.800 | 4.300 | 1.290.000 |
| Beta con usuarios selectos | 100 | 10 × 250 | 2.500 | 90 × 20 | 1.800 | 4.300 | 430.000 |
| Regresión Inc. 2 | 200 | 10 × 250 | 2.500 | 90 × 20 | 1.800 | 4.300 | 860.000 |

| Otras APIs | Unidades | Tarifa supuesta COP | Costo COP |
|---|---:|---:|---:|
| RI-04 · 2FA | 10.000 desafío | 20 | 200.000 |
| RI-05 · correo | 10.000 mensaje | 10 | 100.000 |
| RI-03 · pasarela sandbox | 1 sandbox | 0 | 0 |

Costo base de APIs de pruebas y beta: **COP 2.880.000**. RI-06 es cámara/navegador y no genera factura de proveedor; su construcción ya está en ACT. El sandbox RI-03 se supone sin comisiones reales; no se presupuestan transacciones productivas. El entorno aislado posterior de garantía ya tiene una provisión propia y no consume este tope de pruebas/beta.

### Contingencia por valor monetario esperado

Se conserva la probabilidad cualitativa del registro (distinta del nivel de riesgo `P × I` de `05a`). Para la oferta, el equipo adoptó como supuestos las probabilidades Baja = 10 %, Media = 30 % y Alta = 60 %, la reserva de gestión del 10 % de la línea base y el honorario del 10 % sobre el presupuesto total. Las probabilidades son estimaciones distintas de los puntajes 1/2/3 de la matriz. Cada impacto es un escenario monetario residual: horas extraordinarias × tarifa + costo directo. El VME es probabilidad × impacto.

| Riesgo | Probabilidad / p supuesta | Base del impacto incremental | Impacto COP | VME COP |
|---|---|---|---:|---:|
| RSG-01 | Media / 30% | 40 h × 50.000 + 0 directos. Revisión extraordinaria de evidencias/falsos positivos, fuera del piloto ya incluido. | 2.000.000 | 600.000 |
| RSG-02 | Alta / 60% | 24 h × 65.000 + 0 directos. Rediseño residual por negociación del bloqueo; el diseño ordinario ya está en ACT-05. | 1.560.000 | 936.000 |
| RSG-03 | Media / 30% | 32 h × 60.000 + 600.000 directos. Escalado excepcional y ajuste de capacidad, fuera del entorno/prueba de carga normal. | 2.520.000 | 756.000 |
| RSG-04 | Media / 30% | 64 h × 60.000 + 0 directos. Migración extraordinaria de un conector por proveedor; no construir el mock normal. | 3.840.000 | 1.152.000 |
| RSG-05 | Media / 30% | 160 h × 60.000 + 0 directos. Retrabajo por subestimación no atribuible a otra amenaza; no correcciones ordinarias. | 9.600.000 | 2.880.000 |
| RSG-06 | Alta / 60% | 24 h × 50.000 + 0 directos. Atención extraordinaria de desconexiones; autoguardado/pruebas ya incluidos. | 1.200.000 | 720.000 |
| RSG-07 | Media / 30% | 40 h × 50.000 + 0 directos. Revisión manual adicional de calificación; no el piloto preventivo ni RF-06. | 2.000.000 | 600.000 |
| RSG-08 | Media / 30% | 40 h × 60.000 + 0 directos. Corrección extraordinaria de sobrecarga del conector; no su prueba de 300 ms. | 2.400.000 | 720.000 |
| RSG-09 | Baja / 10% | 80 h × 60.000 + 2.000.000 directos. Contención y recuperación de incidente más apoyo especializado. Excluye multas y reputación no estimables. | 6.800.000 | 680.000 |
| RSG-10 | Media / 30% | 50 % × 2.580.000 del consumo base de RI-01 y RI-02. Sobrecosto por examen de IA (RI-01) y antifraude (RI-02). | 1.290.000 | 387.000 |
| RSG-11 | Media / 30% | 24 h × 55.000 + 0 directos. Análisis y rechazo/replanificación de solicitud; nuevas funciones requieren cambio contractual. | 1.320.000 | 396.000 |
| RSG-12 | Media / 30% | 32 h × 60.000 + 0 directos. Compatibilidad extraordinaria de cámara/dispositivos; no matriz normal de navegadores. | 1.920.000 | 576.000 |
| RSG-13 | Media / 30% | 40 h × 60.000 + 0 directos. Ajuste residual de accesibilidad del gesto, adicional a diseño/pruebas WCAG. | 2.400.000 | 720.000 |
| RSG-14 | Media / 30% | 40 h × 60.000 + 0 directos. Transferencia extraordinaria y recuperación ante ausencia; no la revisión cruzada normal. | 2.400.000 | 720.000 |
| RSG-15 | Baja / 10% | 48 h × 60.000 + 500.000 directos. Conciliación/corrección extraordinaria y diferencia menor no recuperable en pruebas. | 3.380.000 | 338.000 |

Las medidas preventivas (mocks, piloto de IA, autoguardado, pruebas de cámara, carga y seguridad) ya están dentro de ACT y C. Rc cubre únicamente trabajo o gasto adicional si se materializa la amenaza. Un incidente se registra con su causa primaria: el mismo retrabajo no se vuelve a cargar a RSG-05 y a RSG-04 o al riesgo técnico que lo produjo. RSG-05 estima desviación independiente por subestimación; sus 160 h no están comprometidas por la reserva de diez días. El conocimiento compartido y revisión normal de RSG-14 tampoco se cobran otra vez. Los nuevos cambios de alcance se cotizan aparte; RSG-11 solo reserva su análisis extraordinario.

RSG-16 y RSG-17 son oportunidades y se excluyen de Rc. En RSG-09 se cuantifica contención/recuperación, no multas ni daño reputacional sin base de valoración; en RSG-15 solo corrección y una diferencia acotada de pruebas, sin inventar pérdida productiva. La suma de VME no cubre el peor caso de todas las amenazas ni garantiza un nivel de confianza. Los escenarios y las dependencias son supuestos para acordar con el cliente.

| Concepto | Valor | Justificación |
|---|---:|---|
| Costo estimado C | COP 206.120.000 | Personal 191.550.000 + nube/garantía/otros 11.690.000 + APIs 2.880.000 |
| Reserva de contingencia Rc | COP 12.181.000 | Σ VME de las 15 amenazas monetizadas |
| Línea base C + Rc | COP 218.301.000 | Costo planeado acumulado en curva S |
| Reserva de gestión Rg | COP 21.830.100 | 10 % de C + Rc; fuera de línea base para riesgos no identificados |
| Presupuesto total | COP 240.131.100 | C + Rc + Rg |
| Honorario de la consultora | COP 24.013.110 | 10 % sobre el presupuesto total, como supuesto de la oferta |
| Precio calculado para el contrato | COP 264.144.210 | Presupuesto total + honorario; sin sumar reservas nuevamente |

**Tope de APIs para conciliar con el contrato: COP 3.267.000**, incluido en el precio calculado. Suma el consumo base de todas las APIs (2.880.000) y el VME de RSG-10 (387.000). Si el consumo de RI-01 y RI-02 aumenta un 50 %, el costo de todas las APIs sería 4.170.000 y superaría el tope. Configurar alertas al 80 % y bloqueo de consumo pago adicional al 100 %, usar dobles para pruebas no esenciales y acordar con el cliente cualquier ampliación por el control de cambios de la cláusula 6.

### Pagos por hitos

Las fechas siguientes son fechas nominales de entrega (sin festivos) y de aceptación prevista bajo validación conjunta sin observaciones mayores; cada pago solo se causa con el acta de aceptación definitiva (no por aceptación condicional ni por llegar a la fecha nominal), conforme a las cláusulas 4.3, 5.2 y 7.3 del contrato.

| Pago | Hito | Fecha prevista | Porcentaje | Valor COP |
|---|---|---|---:|---:|
| 1 | M1 | 2027-01-22 | 20 % | 52.828.842 |
| 2 | M2 | 2027-02-05 | 20 % | 52.828.842 |
| 3 | M3 | 2027-04-09 | 30 % | 79.243.263 |
| 4 | M4 | 2027-07-09 | 30 % | 79.243.263 |
| Total | | | 100 % | 264.144.210 |

## Curva S

![Línea base acumulada semanal y techo del presupuesto total](images/06b-curva-s.png)

El inventario de libros de cálculo está en [[06a-Intro-Estimacion]]. El archivo [`presupuesto-curva-s.xlsx`](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27/blob/main/docs/adjuntos/presupuesto-curva-s.xlsx) contiene las tablas con fórmulas y la imagen de la curva para los supuestos de esta versión. La curva distribuye el costo laboral según los días planificados de ACT; nube y APIs, uniformemente en sus ventanas; Rc, en la ventana de exposición de cada amenaza. Rc representa fondos disponibles, no una predicción de que todos los eventos ocurrirán. La garantía se provisiona completa en M4 y explica el salto de cierre. El gráfico representa el costo planeado.

La semana 26 termina en **COP 218.301.000**, exactamente C + Rc. El techo aparte es **COP 240.131.100**; la diferencia es Rg. El honorario no está en ninguna de las dos series. Comparar semanalmente costo real y avance aceptado con la línea base, investigar las desviaciones y registrar la decisión antes de usar Rc; la dirección autoriza Rg y cualquier cambio de línea base.

| Semana | Corte | Línea base semanal COP | Línea base acumulada COP |
|---:|---|---:|---:|
| 1 | 2027-01-15 | 9.026.923 | 9.026.923 |
| 2 | 2027-01-22 | 9.026.923 | 18.053.846 |
| 3 | 2027-01-29 | 10.537.923 | 28.591.769 |
| 4 | 2027-02-05 | 8.737.923 | 37.329.692 |
| 5 | 2027-02-12 | 9.596.580 | 46.926.272 |
| 6 | 2027-02-19 | 9.596.580 | 56.522.852 |
| 7 | 2027-02-26 | 9.596.580 | 66.119.431 |
| 8 | 2027-03-05 | 6.796.580 | 72.916.011 |
| 9 | 2027-03-12 | 10.242.722 | 83.158.733 |
| 10 | 2027-03-19 | 10.242.722 | 93.401.456 |
| 11 | 2027-03-26 | 9.457.937 | 102.859.393 |
| 12 | 2027-04-02 | 9.457.937 | 112.317.329 |
| 13 | 2027-04-09 | 7.111.151 | 119.428.481 |
| 14 | 2027-04-16 | 7.407.305 | 126.835.785 |
| 15 | 2027-04-23 | 6.807.305 | 133.643.090 |
| 16 | 2027-04-30 | 8.290.638 | 141.933.729 |
| 17 | 2027-05-07 | 8.290.638 | 150.224.367 |
| 18 | 2027-05-14 | 8.290.638 | 158.515.005 |
| 19 | 2027-05-21 | 4.957.305 | 163.472.310 |
| 20 | 2027-05-28 | 10.612.543 | 174.084.853 |
| 21 | 2027-06-04 | 7.916.543 | 182.001.396 |
| 22 | 2027-06-11 | 7.916.543 | 189.917.939 |
| 23 | 2027-06-18 | 8.528.122 | 198.446.061 |
| 24 | 2027-06-25 | 528.122 | 198.974.184 |
| 25 | 2027-07-02 | 4.268.408 | 203.242.592 |
| 26 | 2027-07-09 | 15.058.408 | 218.301.000 |

Los valores semanales se muestran redondeados al peso; las fórmulas acumulan con precisión completa. El redondeo de filas no se vuelve a sumar para obtener el total.

## Resumen y conclusión del trabajo práctico en GitHub Projects

El cronograma contiene cuatro hitos y 24 actividades ACT derivadas de los 16 paquetes de la EDT. Cada ACT contiene O/M/P, TE, σ, ES/EF/LS/LF, holgura, predecesoras, semanas y horas por persona; el libro verifica una carga de máximo 8 h/día y 40 h/semana. La vista **Roadmap** del Project **#22** («PMP — grupo-27») muestra las actividades con fechas **Start date** y **Target date**. Cada actividad está asignada a su hito (Milestone), y la etiqueta `ruta-critica` identifica las que tienen holgura cero.

Los hitos son M1 (22-ene-2027), M2 (5-feb), M3 beta (9-abr) y M4 final (9-jul), con 26 semanas desde el 11-ene. Ruta crítica protegida: ACT-01 → ACT-03 → ACT-05 → ACT-08 → ACT-10 → ACT-11 → ACT-12 → ACT-13 → ACT-18 → ACT-19 → ACT-20 → ACT-21 → ACT-22 → ACT-24. El Inc. 2 incluye diez días de reserva consumible; la probabilidad de cierre es de 97,38 % (probabilidad calculada con la media y la desviación estándar PERT de la ruta crítica, como en el ejemplo de clase (Gestión de Riesgos, diap. 42)).

La beta conserva media de 65 días, σ = 3,6056 días y probabilidad aproximada de 50 %. El equipo evaluó un colchón de cuatro días para M3 con las dependencias y cargas de [`cronograma-PERT-CPM.xlsx`](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-27/blob/main/docs/adjuntos/cronograma-PERT-CPM.xlsx). La construcción de módulos ya corre en paralelo y el examen adaptativo fija su duración (`#90 [ACT-08]`). Integración y verificación ocupan cada una a cuatro personas durante diez días (`#92 [ACT-10]` y `#93 [ACT-11]`). Los paquetes del segundo incremento ya están separados en [[04c-Modelo-Ciclo-Vida]]. Con ese desglose no se pudo justificar el margen. El margen antes de M3 sigue siendo un riesgo para la oferta con las fechas y duraciones O/M/P del cronograma. RSG-05 exige revisión semanal, priorización dentro del Inc. 1 y replanificación de detalle; la contingencia de apelaciones en beta es revisión manual acordada con el cliente, sin afirmar que RF-06 esté construida antes del Inc. 2. No se toma la reserva final como colchón de M3.

El presupuesto y la curva complementan el cronograma del Project. Las fichas de hitos y actividades especifican fechas y dependencias. [[Home]] reúne las referencias del proyecto.

### Fuentes y soporte de cálculo

- La hoja de cálculo adjunta del cronograma; [[08b-Contrato]], cláusulas 5, 6, 9 y 18.
- Sesión 06 del curso (Proceso de Proyecto), diap. 12–13: recursos, línea base, reservas y curva de gasto.
- Material del curso sobre Gestión de Riesgos, diap. 18–20 y 40–41: VME y su diferencia frente al peor caso; diap. 47: respuestas con esfuerzo, contingencia y colchón.
- Los 17 riesgos están publicados como issues #66 a #82. [[05a-Intro-Gestion-Riesgos]] reúne el registro. Los escenarios monetarios y las probabilidades de la oferta se explican en esta página.

La hoja de cálculo adjunta conserva las fórmulas y los supuestos para revisar y actualizar el presupuesto y la curva S.

### Valores para el contrato

Estos valores sirven de referencia para [[08b-Contrato]]. El tratamiento tributario se define antes de la firma.

| Concepto | Valor |
|---|---|
| Precio total del contrato (COP) | 264.144.210 |
| Pago del hito M1 (20 %, COP) | 52.828.842 |
| Pago del hito M2 (20 %, COP) | 52.828.842 |
| Pago del hito M3 (30 %, COP) | 79.243.263 |
| Pago del hito M4 (30 %, COP) | 79.243.263 |
| Fecha de inicio | 2027-01-11 |
| Fecha del hito M1 | 2027-01-22 |
| Fecha del hito M2 | 2027-02-05 |
| Fecha del hito M3 (beta) | 2027-04-09 |
| Fecha del hito M4 (versión final) | 2027-07-09 |
| Tope contractual de consumo de APIs (COP) | 3.267.000 |
