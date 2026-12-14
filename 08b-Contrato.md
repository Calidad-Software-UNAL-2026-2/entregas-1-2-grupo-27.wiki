# Paso 8.3 — Contrato

## Introducción

- **Precio fijo.** El tipo de contrato define quién asume el riesgo si el trabajo cuesta más (diap. 32). Se elige precio fijo porque ProCertify tiene una línea base estable (36 RF y 18 RNF con criterios o métricas, `04c`) y la diap. 35 lo recomienda con requisitos claros; se descartan el costo más honorario fijo (para investigación) y el costo más porcentaje (prohibido por el FAR).
- **Por hitos.** Cuatro pagos ligados a M1 arranque, M2 diseño, M3 beta (mes 3) y M4 entrega final (mes 6), como propone la diap. 40; las fechas de los hitos corresponden a fechas nominales de entrega (sin festivos), cada pago se causa únicamente con el acta de aceptación definitiva y el siguiente incremento puede arrancar mediante aceptación condicional mientras corren revisiones o correcciones no bloqueantes (plazos en días hábiles colombianos).
- **Riesgos.** El precio fijo deja el sobrecosto en el Proveedor (diap. 34), así que se acota con cláusulas tomadas del registro: control de cambios (RSG-11, `#72`), proveedores externos sin exoneración automática (RSG-04), tope de costos de APIs (RSG-10) y una penalización con base y tope, que responde las preguntas de la diap. 42.
- **Dominio.** La beta se acepta con al menos el 70 % de las HU resueltas en Beta (≥ 26 de 36 HU, de las 27 planificadas en el Incremento 1, difiriendo a M4 los criterios que dependen de `[MOD-09]` o `[MOD-10]`) y una cuenta de cada tipo de usuario (`01`); el examen usa pantalla completa cuando el navegador lo permite, advierte al intentar cerrar y registra las pérdidas de foco (`#67 [RSG-02]`); como las apelaciones (`RF-06`) llegan en el Incremento 2, la beta usa revisión manual (RSG-01, RSG-07); y los datos biométricos se tratan bajo la Ley 1581 de 2012 (RSG-09, `#71`).
- **Estructura.** Sigue la de la clase (diap. 40 a 43), con Anexo 1 de entregables y aceptación, y termina con la lista de verificación de la diap. 38. Como advierte la diap. 39, un contrato real debe revisarlo un abogado.

---

# CONTRATO DE DESARROLLO DE SOFTWARE A PRECIO FIJO POR HITOS — PLATAFORMA «PROCERTIFY»

**Lugar y fecha:** Medellín, en la fecha de firma posterior a la adjudicación de la licitación.

## Identificación de las partes

| Parte | Datos |
|---|---|
| **EL CLIENTE** (adquiriente) | **ProCertify S.A.S.**, sociedad que contrata el desarrollo de la plataforma de certificación profesional, actuando por medio de su representante legal. |
| **EL PROVEEDOR** (suministrador) | **Grupo 27 Consultores de Software**, equipo proponente integrado por Samuel Andrade, Juan Pablo Angel, Danna Perez y Samuel Gutierrez, actuando por medio de su coordinador. |

## Preámbulo

**A.** El Cliente requiere una plataforma web para administrar exámenes de certificación profesional de forma 100 % virtual y emitir credenciales que las empresas puedan verificar, porque los exámenes físicos limitan el acceso de los candidatos y encarecen el proceso para ellos y para las instituciones.

**B.** El Cliente formuló su necesidad en una solicitud de propuesta (el «Enunciado»: sistema de certificación profesional «ProCertify», con beta a los tres meses y versión final a los seis). El Proveedor respondió con una propuesta técnica y económica, y el Cliente lo seleccionó.

**C.** Las partes revisaron la Línea Base de Requisitos y el Registro de Riesgos del proyecto, y acordaron que las respuestas a esos riesgos formen parte de las obligaciones de este contrato.

**D.** Las partes pactan un contrato de **precio fijo por hitos**, con aceptación por incrementos, en los términos que siguen.

---

## Cláusula 1. Definiciones

1.1. **Plataforma o ProCertify:** el sistema descrito en el Enunciado y en la Línea Base de Requisitos.

1.2. **Línea Base de Requisitos:** los 11 módulos (`#1` a `#11`, MOD-00 a MOD-10), los 36 requisitos funcionales (RF-01 a RF-36) y los 18 requisitos no funcionales (RNF-01 a RNF-18) registrados como issues `#12` a `#65` del repositorio del proyecto, en la versión vigente a la fecha de firma. Cada RF contiene una historia de usuario y sus criterios de aceptación; cada RNF contiene su métrica y umbral.

1.3. **Historia de Usuario (HU):** cada uno de los 36 RF de la Línea Base. En la **Beta (Hito M3)**, una HU se considera **resuelta en Beta** cuando cumple todos sus criterios de aceptación verificables en el Incremento 1; los criterios expresamente listados en el Anexo 1, sección C, que dependen de módulos del Incremento 2 (`[MOD-09]` o `[MOD-10]`), se difieren a la regresión de M4 y no impiden contar esa HU como resuelta en Beta. En la **Versión Final (Hito M4)**, una HU está **resuelta** únicamente cuando cumple el 100 % de sus criterios de aceptación, incluidos los criterios diferidos de la sección C.

1.4. **Incremento 1 o Beta:** módulos MOD-01, MOD-02, MOD-04, MOD-05, MOD-06, MOD-07 y MOD-08 (27 de los 36 RF planificados, 75 %; umbral mínimo contractual de aceptación: al menos 26 de 36 HU resueltas en Beta, cláusula 8.1.a). **Incremento 2 o Versión Final:** módulos MOD-03, MOD-09 y MOD-10 (9 de los 36 RF restantes, más cualquier HU planificada del Incremento 1 que se haya diferido dentro del margen de la cláusula 8.1.a), completando el 100 % (36 de 36 HU) en M4.

1.5. **Hito:** cada uno de los cuatro puntos de control M1 a M4 de la cláusula 4. **Fecha del Hito:** la fecha nominal de entrega fijada en la cláusula 4.3 (calculada según el calendario nominal sin festivos del cronograma) en la que el Proveedor debe poner el entregable del Hito a disposición del Cliente, completo y en condiciones de ser aceptado. **Fecha de Entrega Conforme:** la fecha en que el Proveedor puso a disposición del Cliente el entregable que finalmente recibe acta de aceptación definitiva. **Aceptación condicional:** el acta prevista en la cláusula 7.3.i que autoriza el inicio del siguiente incremento sin causar el pago del Hito.

1.6. **Servicios Externos:** los servicios de terceros que integra la Plataforma: `RI-01` (IA de calificación de respuestas abiertas), `RI-02` (agente antifraude de reconocimiento facial y de movimiento), `RI-03` (pasarela de pagos), `RI-04` (autenticación en dos factores) y `RI-05` (correo). `RI-06` (cámara y navegador) es una capacidad del dispositivo del usuario y no un servicio contratado.

1.7. **Usuarios Selectos:** las personas que el Cliente designa para probar la Beta y validar la Versión Final.

1.8. **Defecto bloqueante:** el que impide completar el flujo principal de un tipo de usuario o incumple `RNF-05`, `RNF-06` o `RNF-17`. **Defecto mayor:** el que incumple un criterio de aceptación o un umbral de un RNF sin impedir el flujo principal. **Defecto menor:** el que no incumple ningún criterio de aceptación ni umbral.

1.9. **Registro de Riesgos:** los issues `[RSG-XX]` del proyecto (`#66` a `#82`).

1.10. **Día hábil colombiano y calendario contractual:** se entiende por **día hábil colombiano** de lunes a viernes, excluidos los festivos oficiales en Colombia. Todos los plazos contractuales de revisión, corrección, notificación, respuesta, garantía, mora operativa y eventuales reprogramaciones de fechas se cuentan en **días hábiles colombianos**. Por su parte, las Fechas de los Hitos de la cláusula 4.3 son **fechas fijas nominales de entrega** provenientes del cronograma base (lunes a viernes, 5 días por semana, sin modelar festivos); si una Fecha del Hito coincide con un festivo en Colombia, la puesta a disposición se efectúa el día hábil colombiano inmediatamente anterior o siguiente según acuerden las partes en la reunión de seguimiento previa, sin constituir retraso imputable.

1.11. **Datos Personales, Datos Sensibles y Datos Biométricos:** los definidos en la Ley 1581 de 2012. Las imágenes de cámara y los registros del sistema antifraude de `[MOD-05]` incluyen Datos Biométricos.

## Cláusula 2. Objeto

El Proveedor se obliga a diseñar, desarrollar, probar y entregar al Cliente la Plataforma, conforme al **Anexo 1** (entregables y criterios de aceptación) y a la Línea Base de Requisitos, y a prestar el soporte por garantía de la cláusula 18. El Cliente se obliga a pagar el precio de la cláusula 5 y a cooperar según la cláusula 13. El Anexo 1 es la base para decidir si el producto cumple lo pactado.

## Cláusula 3. Alcance

3.1. **Incluye:** diseño, desarrollo, pruebas, implementación en la nube de los módulos MOD-01 a MOD-10, integración con los Servicios Externos (cláusula 10), documentación técnica y de usuario, y mantenimiento y soporte durante el período de garantía (cláusula 18).

3.2. **No incluye:**

a) exámenes presenciales o físicos;

b) aplicaciones móviles nativas para iOS o Android: el alcance es una plataforma web compatible con navegadores basados en Chromium, Mozilla Firefox y Safari en versiones estables (`RNF-11`, `#33`);

c) creación de contenido académico: cursos, material de estudio y bancos de preguntas son responsabilidad de las instituciones educativas y de los organismos de certificación;

d) una pasarela de pagos propia, contabilidad o facturación electrónica: el pago se delega a un servicio externo (`RI-03`);

e) la operación productiva de la Plataforma después de la aceptación final, salvo la garantía de la cláusula 18.

3.3. **Prelación.** Si hay contradicción, prevalece este orden: el cuerpo del contrato, el Anexo 1, la Línea Base de Requisitos (issues) y, por último, el Enunciado y su extensión (`01`). Por ejemplo, la Línea Base fija el tiempo de carga de página en 2 segundos (`RNF-01`, `#23`) aunque el Enunciado también menciona 3 segundos.

3.4. **Coherencia de los requisitos.** El Cliente declara que revisó la Línea Base y que cubre sus necesidades. Cualquier ambigüedad o contradicción detectada después se resuelve por el procedimiento de la cláusula 12, sin que el Proveedor pueda interpretar de forma unilateral.

## Cláusula 4. Incrementos, hitos y plazo

4.1. El desarrollo es **incremental**, en dos incrementos (`04c`). La arquitectura de los diez módulos se define completa en el Incremento 1, para que el Incremento 2 solo agregue microservicios.

4.2. **Fecha de Inicio:** 11 de enero de 2027. **Plazo total:** seis (6) meses nominales, hasta la Fecha del Hito M4. Si la Fecha de Inicio se aplaza por una causa atribuible al Cliente, las Fechas de los Hitos se reprograman corriendo el mismo número de **días hábiles colombianos** (cláusula 1.10).

4.3. Hitos, contenido (códigos de la EDT del Anexo 1) y fechas nominales de entrega (sin festivos):

| Hito | Nombre | Contenido (EDT) | Fecha del Hito (entrega nominal) |
|---|---|---|---|
| **M1** | Arranque, línea base y acuerdos con proveedores | 1.1 y 1.3 (servicios de la Beta) | 22 de enero de 2027 |
| **M2** | Arquitectura y diseño del Incremento 1 | 1.2 (entorno Beta), 2.1, 2.2 | 5 de febrero de 2027 |
| **M3** | Beta aceptada (mes 3) | 2.3, 2.4, 2.5, 2.6 | 9 de abril de 2027 |
| **M4** | Versión final aceptada y cierre (mes 6) | 1.2 (entorno final), 1.3 (`RI-03`), 3.1 a 3.5, 4.1, 4.2 | 9 de julio de 2027 |

Las fechas anteriores son fechas nominales de entrega del Proveedor. En el cronograma base (`06a`, `06b`), las semanas previas a M3 (`ACT-12`, 5–9 de abril) y a M4 (`ACT-22` y `ACT-24`, 28 de junio–9 de julio) prevén validación conjunta con el Cliente para cerrar la aceptación en la propia Fecha del Hito cuando no surgen defectos bloqueantes ni mayores. Cuando el Cliente ejerza su plazo posterior de revisión formal en días hábiles colombianos (cláusula 7.3.b), el siguiente incremento puede iniciar de inmediato mediante **aceptación condicional** (cláusula 7.3.i), mientras que el pago del Hito solo se causa con el acta de aceptación definitiva (cláusula 5.2).

4.4. La Beta de M3 contiene el flujo completo de certificación (registro, examen con antifraude, calificación y certificado). En la Beta las certificaciones se habilitan **sin cobro**, porque los pagos (`[MOD-10]`) llegan en el Incremento 2.

4.5. Las fechas nominales se calcularon con base en las estimaciones del Proveedor (`06a`, `06b`); su cumplimiento, las revisiones en días hábiles colombianos y las eventuales reprogramaciones se rigen por las cláusulas 1.10, 7.3 y 19.

## Cláusula 5. Precio y forma de pago

5.1. **Precio.** El precio total y fijo es de **264.144.210 pesos colombianos (COP)**. El tratamiento del IVA y de las retenciones se determina antes de la firma según la situación tributaria de las partes. Cubre todos los costos del Proveedor (personal, infraestructura de desarrollo, pruebas y Beta, licencias, consumo de Servicios Externos hasta el tope de la cláusula 6, reservas de riesgo y la garantía de la cláusula 18). Salvo lo previsto en las cláusulas 6 y 12, el Proveedor asume cualquier sobrecosto.

5.2. **Pagos ligados a Hitos.** El precio se paga en cuatro pagos. Su suma es igual al 100 % del precio total. Cada pago se causa **únicamente** con la firma del acta de aceptación definitiva del Hito (no con la puesta a disposición nominal ni con una aceptación condicional de la cláusula 7.3.i). Las fechas previstas de aceptación de `06b` coinciden con las fechas nominales de entrega de la cláusula 4.3 bajo el supuesto de validación conjunta sin observaciones mayores; en todo caso prevalece el trámite real de la cláusula 7.3.

| Pago | Hito | Porcentaje | Valor (COP) | Condición de exigibilidad |
|---|---|---|---|---|
| 1 | M1 — Arranque, línea base y acuerdos con proveedores | 20 % | 52.828.842 | Acta de aceptación definitiva de M1 |
| 2 | M2 — Arquitectura y diseño del Incremento 1 | 20 % | 52.828.842 | Acta de aceptación definitiva de M2 |
| 3 | M3 — Beta aceptada | 30 % | 79.243.263 | Acta de aceptación definitiva de la Beta (cláusula 8) |
| 4 | M4 — Versión final aceptada y cierre | 30 % | 79.243.263 | Acta de aceptación definitiva final y de cierre |
| | **Total** | **100 %** | **264.144.210** | |

5.3. **Facturación y plazo.** Firmada el acta de aceptación definitiva del Hito, el Proveedor emite la factura y el Cliente la paga dentro de los treinta (30) días calendario siguientes a su radicación. No hay anticipo. Cada pago es independiente y la aceptación de un Hito no implica la aceptación de la Plataforma completa.

5.4. **Mora del Cliente.** El retraso en el pago causa intereses de mora a la tasa máxima legal permitida. Si la mora supera quince (15) días hábiles y el Proveedor la notificó por escrito, puede suspender el trabajo hasta el pago, y los días de suspensión no cuentan como retraso suyo.

5.5. **Compensación.** El Cliente puede descontar de la factura de un Hito la penalización que haya liquidado por escrito según la cláusula 19, con el cálculo y las fechas que la sustentan.

## Cláusula 6. Costos de servicios externos y de infraestructura

6.1. **Pruebas y Beta.** Durante el desarrollo, las pruebas y la Beta, el Proveedor contrata y paga los Servicios Externos y la infraestructura en la nube. El consumo de APIs de pago por uso (en especial `RI-01` por respuesta calificada y `RI-02` por minuto de video analizado) está incluido en el precio hasta un **tope de 3.267.000 COP**, calculado en el presupuesto (`06b`) como respuesta al riesgo RSG-10.

6.2. **Control.** El Proveedor configura topes de consumo y alertas en cada proveedor, reporta el consumo acumulado en cada informe de avance y avisa por escrito al Cliente cuando alcance el 80 % del tope. Al alcanzar el 100 %, bloquea nuevo consumo de pago adicional y tramita cualquier ampliación según las cláusulas 6.3 y 12, conforme a `06b`.

6.3. **Exceso sobre el tope.** Lo asume el **Cliente** si se debe a un uso mayor que el aprobado en el Plan de Beta (más Usuarios Selectos, exámenes o duración) o a un cambio aprobado según la cláusula 12; el Proveedor lo cobra a costo, contra soportes del proveedor externo y sin honorario adicional. Lo asume el **Proveedor** si se debe a pruebas repetidas evitables, a una mala configuración suya o a un incumplimiento de lo previsto en 6.2.

6.4. **Plan de Beta.** Es un entregable de M2 (Anexo 1, EDT 2.2) que fija el número de Usuarios Selectos, la cantidad estimada de exámenes y la duración de la Beta, así como la concurrencia máxima para la prueba de carga de M3. El Cliente lo aprueba y se usa como base para la cláusula 6.3 y la prueba de M3. La prueba de M4 sigue el protocolo del Anexo 1, sección B (`#24 [RNF-02]`).

6.5. **Consumo productivo.** El consumo de Servicios Externos con usuarios reales fuera de la Beta, y la infraestructura en la nube posterior a la aceptación final, están a cargo del Cliente. Al aceptar la Versión Final, el Proveedor cede al Cliente su posición en los acuerdos con los proveedores externos, o colabora para que el Cliente los suscriba, y le entrega las credenciales y la configuración correspondientes.

## Cláusula 7. Entregables, criterios y procedimiento de aceptación

7.1. **Entregables.** Son los del Anexo 1, ligados a la EDT, a los RF y a los RNF. Cada entregable tiene criterios de aceptación medibles.

7.2. **Verificación y validación.** El Proveedor **verifica** (comprueba con evidencia que se cumplen los requisitos) y entrega, con cada Hito, el informe de verificación y la matriz de trazabilidad de cada RF y RNF hasta el componente que lo cumple y la prueba que lo demuestra. El Cliente **valida** (comprueba con usuarios reales que la Plataforma sirve para su uso previsto) mediante los Usuarios Selectos.

7.3. **Procedimiento.**

a) **Notificación.** El Proveedor notifica por escrito la entrega del Hito, con el informe de verificación y la matriz de trazabilidad.

b) **Revisión del Cliente.** Dentro de cinco (5) **días hábiles colombianos** para M1 y M2, y de diez (10) **días hábiles colombianos** para M3 y M4, contados desde la notificación de entrega (sin perjuicio de cerrarse dentro de la misma ventana cuando la validación se ejecute conjuntamente durante `ACT-12` o `ACT-22`/`ACT-24`), el Cliente firma el acta de aceptación definitiva o comunica por escrito sus observaciones. Cada observación indica el criterio incumplido, la evidencia y la clasificación del defecto (bloqueante, mayor o menor).

c) **Causal de rechazo.** El Cliente solo puede rechazar un entregable por incumplir un criterio del Anexo 1 o un requisito de la Línea Base. Una petición distinta es un cambio de alcance (cláusula 12).

d) **Corrección.** El Proveedor corrige los defectos bloqueantes y mayores dentro de diez (10) **días hábiles colombianos** desde la notificación de las observaciones y entrega de nuevo. Los defectos menores no impiden la aceptación y se corrigen durante la garantía o en el Hito siguiente, según los liste el acta.

e) **Segunda revisión.** El Cliente la hace en cinco (5) **días hábiles colombianos** y se limita a las observaciones previas.

f) **Persistencia.** Si persisten defectos bloqueantes o mayores, se aplica el escalamiento de la cláusula 13.4 y el retraso sigue contando según la cláusula 19. El ciclo de corrección y revisión se repite hasta la aceptación o la terminación del contrato.

g) **Condición de aceptación definitiva.** Solo se firma el acta de aceptación definitiva si se cumplen todas las condiciones del Anexo 1 para el Hito: sin defectos bloqueantes ni mayores abiertos.

h) **Silencio.** El silencio del Cliente no equivale a aceptación. Los días hábiles colombianos en que el Cliente exceda los plazos de este numeral no cuentan como retraso del Proveedor (cláusula 19.4).

i) **Aceptación condicional y arranque del siguiente incremento.** Para evitar que los plazos de revisión formal de los literales (b) o (e) detengan el inicio de la fase o del incremento siguiente (en especial el arranque del Incremento 2 en `ACT-13` tras la entrega de M3), las partes pueden firmar un **acta de aceptación condicional** cuando el entregable haya sido puesto a disposición sin defectos bloqueantes conocidos y existan observaciones en revisión o corrección no bloqueante. La aceptación condicional autoriza iniciar de inmediato las actividades del siguiente incremento, **no causa el pago del Hito** (que permanece condicionado al acta de aceptación definitiva de la cláusula 5.2) y no exonera al Proveedor de cerrar los defectos mayores conforme a los literales (d) a (g). Si el Cliente utiliza su plazo de revisión formal sin otorgar aceptación condicional y ello impide iniciar las actividades dependientes del incremento siguiente, los días hábiles colombianos de espera de revisión del Cliente no cuentan como retraso del Proveedor y corren proporcionalmente las fechas nominales posteriores (cláusulas 1.10 y 19.4).

7.4. **Requisitos que se miden en el tiempo.** `RNF-03` (disponibilidad mensual ≥ 99,9 %, `#25`) y `#26 [RNF-04]` (MTBF ≥ 1000 horas y MTTR < 43 minutos por incidente) no se pueden demostrar con una prueba corta. Antes de la aceptación final, el Proveedor demuestra la capacidad de cumplirlos según el Anexo 1: deja configurado el monitoreo, mide la disponibilidad durante la Beta y las pruebas, y comprueba el MTTR (tiempo medio de recuperación) con simulacros de falla y recuperación. Para cada ventana de observación se reporta el promedio de los tiempos de recuperación por incidente y se distingue entre fallas reales y simuladas. Si no hubo incidentes en la ventana se registra que el MTTR no se pudo calcular. El tiempo real acumulado de caída se contrasta con la disponibilidad mensual de `#25 [RNF-03]`. Durante la garantía, la operación de la Plataforma está a cargo del Cliente (cláusula 3, literal e); los indicadores se calculan con los registros de esa operación y el Proveedor solo responde, según la cláusula 18, por los incumplimientos causados por defectos del software.

## Cláusula 8. Aceptación de la Beta (Hito M3)

8.1. La Beta se acepta cuando se cumplen **todas** estas condiciones:

a) **Setenta por ciento (70 %) de las HU resueltas en Beta.** La medida es la cantidad de HU de la Línea Base resueltas en Beta conforme a la cláusula 1.3, sin ponderar por tamaño. El 70 % de 36 HU equivale a 25,2, que se redondea hacia arriba a un umbral mínimo contractual de **al menos 26 de las 36 HU** (de las 27 HU planificadas en el Incremento 1). Las ocho (8) HU del Incremento 1 con criterios dependientes de `[MOD-09]` o `[MOD-10]` (cláusula 11.4 y Anexo 1, sección C) cuentan como resueltas en Beta cuando cumplen todos sus criterios verificables en el Incremento 1; sus criterios diferidos se verifican obligatoriamente en la regresión de M4. Si una de las 27 HU planificadas no alcanza a quedar resuelta en M3 (manteniendo al menos 26 de 36 HU resueltas en Beta, sin afectar los flujos principales de 8.2 ni dejar defectos bloqueantes abiertos), dicha HU queda registrada en el acta de M3 como trabajo obligatorio del Incremento 2 (EDT 3.1 y 3.4), sin reducir el alcance total de 36 de 36 HU exigido en M4.

b) **Una cuenta de cada tipo de usuario.** Los Usuarios Selectos crean, y usan sin errores bloqueantes, una cuenta de cada uno de los cinco tipos de usuario y completan en ella el flujo principal disponible en la Beta (8.2).

c) **Informe de verificación entregado** (EDT 2.5), sin defectos bloqueantes abiertos.

8.2. **Flujo principal de cada tipo de usuario en la Beta:**

| Tipo de usuario | Flujo principal en la Beta | RF principales |
|---|---|---|
| Candidato | Registro e inicio de sesión con 2FA en cuentas protegidas, selección y programación de una certificación, examen con autoguardado y antifraude, resultado y descarga del certificado | RF-01, RF-02, RF-29 a RF-36, RF-12 a RF-14, RF-17 |
| Organismo de certificación | Registro validado por un administrador, publicación de una certificación y de su examen, consulta de resultados | RF-01, RF-20 a RF-22, RF-15 |
| Institución educativa | Registro y validación por un administrador. La publicación de material (`[MOD-03]`) llega en el Incremento 2 | RF-01, RF-25 |
| Empresa | Registro corto y verificación de un certificado con su código | RF-01, RF-18 |
| Administrador | Validación de organismos e instituciones, gestión de cuentas, moderación y reportes | RF-25 a RF-28 |

8.3. **Calidad en uso en la Beta y la Versión Final.** Las mediciones de `#29 [RNF-07]`, `#30 [RNF-08]` y `#31 [RNF-09]` en M3 sirven como diagnóstico. Sus umbrales se aplican para la aceptación de M4 según el Anexo 1, sección B. Las HU del Incremento 2 (RF-05 a RF-11, RF-23 y RF-24) se exigen en M4.

8.4. **Dependencia de un Servicio Externo.** Una HU que no pueda resolverse porque un proveedor externo no entregó su sandbox o cambió sus condiciones sigue contando como no resuelta, salvo que se cumpla lo dispuesto en la cláusula 10.3.

8.5. **Ajustes posteriores a la Beta.** Un ajuste que corrige un criterio incumplido es un defecto y se corrige sin costo. Un ajuste que mejora o amplía lo pactado es un cambio de alcance (cláusula 12) y entra como insumo del Incremento 2 (EDT 3.1).

8.6. **Naturaleza de la Beta.** Es un ambiente de pruebas con Usuarios Selectos. Mientras no se acepte la Versión Final, el Cliente no emite certificaciones con efectos frente a terceros ni cobra por ellas, y los datos de la Beta siguen lo dispuesto en la cláusula 17.

## Cláusula 9. Requisitos que dependen del navegador, de terceros o del entorno

9.1. **Supervisión del examen (`#67 [RSG-02]`, `#60 [RF-34]`, `RI-06`).** Los navegadores restringen el control de la pestaña o ventana a la detección de la pérdida de foco. La Plataforma mantiene el examen en pantalla completa y en primer plano en la medida en que el navegador lo permita. Advierte al candidato cuando intenta cerrar la pestaña o ventana y detecta y registra cada salida de pantalla completa, pérdida de foco o intento de salida como evento del sistema antifraude. Las partes dejan constancia del acuerdo sobre el criterio 1 en un comentario de `#60 [RF-34]`.

9.2. **Falsos positivos y fraudes no detectados (RSG-01, `#66`; `RF-35`, `#61`; `RF-36`, `#62`; `RI-02`).** El agente antifraude es un servicio externo cuyo comportamiento con cámaras, iluminación y candidatos diversos no se conoce de antemano. El Proveedor no garantiza una tasa de detección del 100 % ni la ausencia de falsos positivos. Se obliga a: definir con el proveedor del agente los parámetros de sensibilidad; probarlos en la Beta con Usuarios Selectos en distintos dispositivos y condiciones de luz; guardar los registros de cada evento (imagen, hora y tipo de alerta) para revisión; y ajustar la sensibilidad con base en la Beta antes de la Versión Final.

9.3. **Calificación de respuestas abiertas (RSG-07; `RF-13`, `#36`; `RI-01`).** La calificación por IA acepta una respuesta con más de 70 % de compatibilidad frente a la respuesta esperada. No garantiza coincidir en cada caso con un evaluador humano. Antes de la Beta, el Proveedor hace un piloto con respuestas de prueba que aportan los organismos de certificación por medio del Cliente, mide el acuerdo entre la IA y un evaluador humano y entrega el resultado. El Cliente pide a los organismos varias respuestas esperadas por cada pregunta abierta.

9.4. **Cámara y dispositivos (RSG-12, `#70`; `RF-33`, `#59`; `RNF-11`, `#33`).** El Proveedor incluye una prueba de cámara y de navegador que el candidato puede hacer antes del examen, prueba el acceso a la cámara en Chromium, Firefox y Safari, y publica los requisitos mínimos de hardware y navegador en la programación del examen. No responde por los dispositivos que no cumplan esos requisitos publicados.

9.5. **Gestos y accesibilidad (RSG-13, `#73`; `RF-35`; `RNF-10`, `#32`).** La Plataforma ofrece gestos alternativos (por ejemplo, mover la cabeza o acercarse a la cámara) que el candidato declara al programar el examen, y muestra toda instrucción también como texto. Entre los Usuarios Selectos de la Beta, el Cliente incluye al menos una persona con discapacidad para validar estos ajustes.

9.6. **Pérdida de conexión (RSG-06, `#68`; `RF-31`, `RF-32`, `RNF-18`, `#65`).** Una caída de red cierra el examen y envía las respuestas del último autoguardado. El Proveedor responde por que la pérdida máxima sea de 5 segundos de trabajo, verificada con pruebas de desconexión simulada, y por mostrar antes del examen una verificación de la conexión y el aviso de este efecto. No responde por la calidad de la red del candidato.

9.7. **Rendimiento y carga (RSG-08, `#69`; RSG-03; `RNF-16`, `#63`; `RNF-01`, `RNF-02`, `RNF-03`).** El Proveedor diseña el envío de video y el procesamiento de eventos del antifraude de forma asíncrona y separada del flujo de preguntas, mide la sobrecarga con y sin antifraude desde el primer prototipo integrado, despliega los microservicios del examen con autoescalado, y hace pruebas de carga antes de M3 con la concurrencia máxima acordada en el Plan de Beta y antes de M4 con la carga de aceptación final del Anexo 1. Si el Cliente requiere una concurrencia por encima del alcance acordado para el hito correspondiente, el aumento se trata como cambio de alcance (cláusula 12). La Plataforma limita los cupos por franja horaria en la programación del examen (`RF-29`, `#55`).

## Cláusula 10. Servicios Externos y dependencia de proveedores

10.1. **Adquisición.** El Proveedor adquiere y gestiona los acuerdos con los proveedores de los Servicios Externos. Para `RI-01`, `RI-02`, `RI-04` y `RI-05` deben estar firmados, con su sandbox disponible, en el Hito M1; para `RI-03` (pasarela de pagos), al cierre de `#96 [ACT-14]` (semanas 14–15, 23 de abril de 2027), antes de iniciar `#101 [ACT-19]` (EDT 3.3, semana 20), dentro de M4.

10.2. **Contenido mínimo de cada acuerdo** (RSG-04): niveles de servicio, penalizaciones del proveedor externo por incumplimiento, condiciones de precio y límites de uso, y topes de consumo (cláusula 6.2). Para `RI-01` y `RI-02`, el Proveedor identifica además al menos un proveedor alterno.

10.3. **Sin exoneración automática.** La falla, el retraso o el cambio de condiciones de un proveedor externo no exonera al Proveedor. Solo es causa no imputable (cláusula 19.4) si el Proveedor prueba que: (a) firmó los acuerdos en los plazos de 10.1; (b) avisó por escrito al Cliente dentro de tres (3) días hábiles de conocer el hecho; (c) aplicó las medidas de mitigación (desarrollo contra un simulador de la API, proveedor alterno y exigencia de los niveles de servicio y de las penalizaciones del acuerdo); y (d) el hecho no se debe a una acción u omisión suya. En ese caso el plazo se extiende solo por el tiempo de afectación que persista después de aplicar la mitigación.

10.4. **Sustitución.** Si debe sustituirse un proveedor externo por su incumplimiento o por cambio de sus condiciones, el Proveedor asume el retrabajo de los conectores. Si la sustitución es una decisión del Cliente, se trata como cambio de alcance (cláusula 12).

10.5. **Decisiones técnicas del Proveedor** (RSG-16, RSG-17). Antes de elegir el SDK del antifraude, el Proveedor evalúa al menos dos alternativas frente a `RNF-16` (≤ 300 ms) y `RNF-17` (confidencialidad), y antes de elegir la librería de componentes del frontend evalúa al menos dos que cumplan WCAG 2.1 nivel AA y verifica la accesibilidad de la elegida (`RNF-10`). Registra las decisiones y las pone a disposición del Cliente. El ahorro de tiempo o de costo que resulte de esas elecciones queda con el Proveedor y no modifica el precio ni el alcance.

10.6. **Pagos y comisiones** (RSG-15, `#74`; `RF-09` a `RF-11`, `#20` a `#22`). El Proveedor usa una pasarela de pagos certificada que asuma el procesamiento y la dispersión, y prueba el cálculo de comisiones con casos límite en la verificación. El Proveedor responde por los errores del cálculo de comisión implementado en la Plataforma, dentro de la garantía. Los errores del procesamiento o de la dispersión que se originen en la pasarela se reclaman según el acuerdo con ella. Después de la aceptación final, la conciliación mensual entre los registros de ProCertify y los reportes de la pasarela es una tarea operativa del Cliente, para la cual la Plataforma entrega la consulta de `RF-11`.

## Cláusula 11. Contingencia de la Beta: apelaciones aplazadas al Incremento 2

11.1. El registro de tickets de soporte (`RF-05`), la apelación de decisiones antifraude y de calificaciones abiertas (`RF-06`, `#17`), la apelación por moderación (`RF-07`) y la resolución administrativa (`RF-08`) pertenecen a `[MOD-09]`, que se entrega en el Incremento 2. **La Beta no los incluye** y el Proveedor no declara lo contrario. Mientras tanto se aplica el procedimiento manual de esta cláusula, porque en la Beta puede haber cierres por fraude y calificaciones de IA discutibles (RSG-01, RSG-07).

11.2. **Procedimiento manual.**

a) El Usuario Selecto presenta su reclamo por correo a la dirección que designa el Cliente (cláusula 13.1.f).

b) El Proveedor entrega al administrador que designa el Cliente las evidencias del caso (los registros antifraude del intento, o la respuesta abierta, la respuesta esperada y el porcentaje de compatibilidad), por un acceso restringido y registrado según `RNF-17`.

c) El administrador decide dentro de cinco (5) días hábiles desde el reclamo y notifica al candidato.

d) Si el cierre por fraude o la calificación se consideran injustificados, se anula el resultado y el candidato puede volver a presentar el examen sin costo.

11.3. Los casos y su resolución se reportan al cerrar la Beta y alimentan el ajuste de la sensibilidad del antifraude (cláusula 9.2), el piloto de calificación (cláusula 9.3) y el diseño de `[MOD-09]` (EDT 3.1 y 3.2).

11.4. **Criterios diferidos.** Algunos criterios de aceptación de HU del Incremento 1 dependen de `[MOD-09]` o de `[MOD-10]` y no pueden probarse en la Beta. Están listados en el Anexo 1, sección C. En la Beta se verifican con el procedimiento manual de esta cláusula o no se exigen, no impiden contar su HU como **resuelta en Beta** (cláusulas 1.3 y 8.1.a) y se verifican obligatoriamente en la regresión de la Versión Final (EDT 3.4).

## Cláusula 12. Control de cambios de alcance

12.1. **Línea base.** El alcance es el de la Línea Base de Requisitos y el Anexo 1. El alcance ya cambió durante la especificación (por ejemplo, la decisión sobre la pasarela de pagos), por lo que las partes acuerdan este control (RSG-11, `#72`).

12.2. **Solicitud.** Cualquiera de las partes solicita un cambio por escrito y, para los requisitos, con un comentario en el issue correspondiente. El Proveedor responde en cinco (5) días hábiles con el análisis de impacto en cronograma, precio y calidad, preparado según el proceso de evaluación y control del proyecto.

12.3. **Aprobación.** El cambio solo es obligatorio si las partes firman una modificación escrita que fija su efecto en precio, Fechas de los Hitos y criterios de aceptación. Sin ella, el Proveedor sigue ejecutando la Línea Base.

12.4. **Incorporación.** Los cambios aprobados se incorporan en el incremento siguiente, no en el que está en curso, salvo que la modificación escrita diga otra cosa.

12.5. **No son cambios** la corrección de defectos, la interpretación de la cláusula 9 ni los ajustes necesarios para cumplir un criterio de aceptación.

## Cláusula 13. Cooperación del Cliente, seguimiento y escalamiento

13.1. El Cliente se obliga a:

a) designar, dentro de cinco (5) días hábiles desde la Fecha de Inicio, un representante con facultad para decidir y firmar actas, y un suplente;

b) aprobar el Plan de Beta en M2 y designar los Usuarios Selectos de la Beta y de la validación de la Versión Final: al menos una persona de cada tipo de usuario y, entre ellas, una persona con discapacidad (cláusula 9.5);

c) revisar y aceptar o rechazar los entregables en los plazos de la cláusula 7.3, y dar las decisiones e información que el Proveedor solicite dentro de tres (3) días hábiles;

d) aportar, por medio de los organismos de certificación y de las instituciones educativas, las respuestas esperadas, las respuestas de prueba para el piloto de la cláusula 9.3 y el contenido académico necesarios para las pruebas, porque su creación está fuera del alcance (cláusula 3.2.c);

e) acordar la concurrencia máxima de M3 en el Plan de Beta (cláusula 6.4). La prueba de M4 se rige por el Anexo 1, sección B;

f) designar el administrador y el correo del procedimiento de la cláusula 11;

g) cumplir las obligaciones del Responsable del tratamiento de la cláusula 17.

13.2. Los retrasos del Cliente en 13.1 amplían las Fechas de los Hitos por el mismo número de días hábiles, siempre que el Proveedor los notifique por escrito dentro de cinco (5) días hábiles de ocurridos.

13.3. **Seguimiento.** El Proveedor entrega un informe de avance cada quince (15) días calendario, con el avance frente al cronograma y a la curva S, el consumo de APIs frente al tope (cláusula 6.2), el estado de los proveedores externos y los riesgos materializados. En cada Hito presenta el perfil de riesgos actualizado del Registro de Riesgos. Las partes se reúnen cada quince (15) días calendario, o cuando lo pida una de ellas.

13.4. **Escalamiento.** Un problema que no se resuelva en la reunión de seguimiento pasa, en este orden, a: (1) los representantes designados en 13.1.a, que deciden en cinco (5) días hábiles; (2) los representantes legales de las partes, que deciden en cinco (5) días hábiles; y (3) la resolución de controversias de la cláusula 22.

## Cláusula 14. Obligaciones del Proveedor

14.1. Ejecutar el contrato según el plan de gestión del proyecto (`08a`) y el modelo incremental de la cláusula 4, y mantener bajo control de configuración las versiones y los cambios de lo que entrega.

14.2. Declarar y mantener la **capacidad** técnica, de personal y de gestión necesaria para cumplir los requisitos y las Fechas de los Hitos.

14.3. **Personal.** Asignar personal competente y mantener la continuidad de cada módulo: cada módulo es conocido por al menos dos personas del equipo (revisión cruzada) y su estado y decisiones quedan documentados. La ausencia de una persona del equipo no es causa no imputable (RSG-14); si se prolonga más de una semana, el Proveedor reasigna el trabajo sin costo ni retraso para el Cliente.

14.4. **Estimación.** Gestionar la desviación frente al cronograma con seguimiento semanal de la curva S y priorizar en el Incremento 1 las HU del flujo de certificación (RSG-05). Una estimación optimista no es causa no imputable.

14.5. Entregar, con cada Hito, el informe de verificación y la matriz de trazabilidad (cláusula 7.2).

14.6. Informar al Cliente, apenas los conozca, de los riesgos materializados y de las acciones de tratamiento tomadas.

## Cláusula 15. Propiedad intelectual

15.1. **Cesión de derechos patrimoniales.** El Cliente será dueño de la Plataforma al terminar el desarrollo y pagar la totalidad del precio. Con el pago del último valor debido, el Proveedor cede al Cliente, de forma exclusiva, los derechos patrimoniales de autor sobre el código fuente, los diseños, la documentación y los demás entregables desarrollados específicamente para este contrato, es decir, los derechos de usar, copiar, distribuir y explotar la obra. La cesión consta por escrito en el acta de aceptación final.

15.2. **Antes del pago total**, el Cliente tiene una licencia de uso no exclusiva sobre lo entregado, limitada a la Beta y a las pruebas.

15.3. **Derechos morales.** Los derechos morales permanecen en cabeza de sus autores conforme al Convenio de Berna.

15.4. **Elementos preexistentes y de terceros.** El Proveedor conserva sus herramientas, plantillas y componentes preexistentes, y otorga al Cliente una licencia no exclusiva, perpetua e irrevocable para usarlos como parte de la Plataforma. Los SDK, las librerías y el software de código abierto se rigen por su licencia; el Proveedor entrega con la Versión Final su listado y declara que sus licencias permiten el uso previsto de la Plataforma. Los Servicios Externos se rigen por los acuerdos con sus proveedores (cláusula 6.5).

15.5. **Contenidos y datos.** Los contenidos académicos de las instituciones y de los organismos, y los datos de la Plataforma, no son del Proveedor ni se ceden: pertenecen a quienes los aportan o al Cliente, según corresponda.

## Cláusula 16. Confidencialidad

16.1. El Proveedor no divulgará la información del Cliente ni la usará para otro fin que este contrato, durante la vigencia y durante cinco (5) años después de su terminación. El Cliente tiene la misma obligación respecto de la información técnica del Proveedor que no sea parte de lo cedido.

16.2. Es información confidencial, entre otra, la de candidatos, los bancos de preguntas y las respuestas esperadas (su filtración compromete la integridad de los exámenes), las imágenes y los registros del antifraude y las credenciales de los Servicios Externos.

16.3. El Proveedor limita el acceso a esa información al personal que la necesite y no usa datos reales de candidatos en pruebas distintas de la Beta.

16.4. No es confidencial la información pública, la que la parte ya conocía legítimamente, y la que deba revelarse por orden de autoridad competente, con aviso previo a la otra parte cuando sea posible.

## Cláusula 17. Protección de datos personales y datos biométricos

17.1. **Roles.** El Cliente es el Responsable del tratamiento y el Proveedor es Encargado del tratamiento de los datos que trate por cuenta del Cliente en la Beta, las pruebas y la garantía. Ambos cumplen la Ley 1581 de 2012 sobre protección de datos personales.

17.2. **Datos sensibles.** Las imágenes de la cámara y los registros biométricos del antifraude son datos sensibles y su tratamiento exige la autorización previa, expresa e informada del candidato según la Ley 1581 de 2012. El Cliente define la finalidad y la política de tratamiento. La Plataforma informa antes del examen qué monitoreo se hará (cámara, señales físicas y bloqueo de pestaña) y solicita la autorización del candidato (`RF-33`, `#59`); sin autorización registrada no se inicia el monitoreo.

17.3. **Medidas de seguridad** (RSG-09, `#71`): cifrado en tránsito con TLS 1.3 (`RNF-05`) y en reposo; acceso a las imágenes y a los registros antifraude solo para los administradores encargados de resolver una apelación o reclamo, con registro de cada consulta (`RNF-17`); y retención por un tiempo máximo que el Cliente fija y la Plataforma aplica después de cerrado el examen o su reclamo, tras el cual se suprimen.

17.4. **Terceros.** Las imágenes se envían al proveedor del agente antifraude (`RI-02`). El Proveedor incluye en el acuerdo con él obligaciones de confidencialidad, seguridad y uso limitado de los datos, e informa al Cliente en qué país se tratan. Si el tratamiento ocurre fuera de Colombia, las partes cumplen las reglas aplicables de protección de datos personales.

17.5. **Incidentes.** El Proveedor informa al Cliente de cualquier acceso no autorizado o pérdida de datos personales dentro de las cuarenta y ocho (48) horas siguientes a conocerlo. Cada parte presenta el reporte que le corresponda ante la Superintendencia de Industria y Comercio, en el plazo y por el canal aplicables.

17.6. **Terminación.** Al terminar el contrato el Proveedor devuelve al Cliente los datos personales y los suprime de sus sistemas, salvo que la ley exija conservarlos.

17.7. El Proveedor responde por el incumplimiento de sus obligaciones como Encargado, y el Cliente por contar con las autorizaciones y la política de tratamiento.

## Cláusula 18. Garantía y soporte

18.1. **Garantía.** La Plataforma funcionará según el Anexo 1 y la Línea Base, sin defectos bloqueantes ni mayores, durante noventa (90) días calendario contados desde la fecha del acta de aceptación final. Durante ese período el Proveedor corrige sin costo los defectos y presta soporte sin costo adicional por correo o por el módulo de soporte (`RF-05`).

18.2. **Tiempos.** El Proveedor responde dentro de un (1) día hábil desde el reporte y corrige: los defectos bloqueantes en dos (2) días hábiles, los mayores en diez (10) días hábiles y los menores en veinte (20) días hábiles.

18.3. **Requisitos que se miden en el tiempo.** Si durante la garantía los registros de operación del Cliente muestran un incumplimiento de `RNF-03` o `RNF-04` causado por un defecto de la Plataforma, el Proveedor corrige ese defecto (cláusula 7.4). La operación y el mantenimiento de la Plataforma no hacen parte de esta garantía.

18.4. **Exclusiones.** La garantía no cubre: cambios o mejoras (cláusula 12); fallas causadas por modificaciones del Cliente o de terceros no autorizados por el Proveedor; fallas de un Servicio Externo que el Proveedor no puede corregir, aunque lo apoya en el reclamo al proveedor; dispositivos que no cumplan los requisitos mínimos publicados (cláusula 9.4); y la infraestructura y la red del Cliente o de los candidatos.

18.5. Terminada la garantía, el mantenimiento y el soporte se pactan en un contrato aparte.

## Cláusula 19. Penalizaciones por retraso

19.1. **Retraso.** Hay retraso cuando la Fecha de Entrega Conforme de un Hito es posterior a su Fecha del Hito (ajustada en días hábiles colombianos si aplican causas no imputables) por causas imputables al Proveedor; el cómputo de días de retraso y de reprogramaciones se hace en **días hábiles colombianos** (cláusula 1.10). El tiempo que el Cliente tarda en revisar dentro de los plazos de la cláusula 7.3 no cuenta como retraso; el tiempo de las correcciones de defectos imputables al Proveedor sí.

19.2. **Tasa y base.** El Proveedor pagará una penalización de **cero coma cinco por ciento (0,5 %) del precio total por cada semana de retraso**, prorrateada por días. Se calcula sobre el precio total, y no solo sobre el pago del Hito retrasado, porque el retraso de un Hito desplaza los siguientes: el Incremento 2 depende de la aceptación (al menos condicional, cláusula 7.3.i) de la Beta.

19.3. **Tope.** La suma de las penalizaciones de todos los Hitos no excederá el **diez por ciento (10 %) del precio total**.

19.4. **Causas no imputables.** No cuentan como retraso del Proveedor: (a) los retrasos del Cliente en revisiones, decisiones, insumos y pagos (cláusulas 5.4, 7.3 y 13); (b) los cambios de alcance aprobados (cláusula 12); (c) la afectación de un proveedor externo que cumpla la cláusula 10.3; (d) la fuerza mayor o el caso fortuito, notificados por escrito dentro de cinco (5) días hábiles; y (e) el uso por el Cliente de un volumen superior al del Plan de Beta (cláusula 6.3). Las ausencias del equipo del Proveedor, las estimaciones optimistas y la falta de planeación no lo son.

19.5. **Procedimiento.** El Cliente notifica por escrito la liquidación con su cálculo. El Proveedor puede objetarla dentro de cinco (5) días hábiles; si no hay acuerdo, se escala según la cláusula 13.4. La penalización se compensa según la cláusula 5.5.

19.6. **Naturaleza.** La penalización es la indemnización pactada por el retraso, sin perjuicio del derecho a terminar el contrato (cláusula 21) ni de la reparación de otros incumplimientos. El incumplimiento de un criterio de aceptación se corrige según la cláusula 7.3 y no se penaliza aparte, salvo por el retraso que cause.

## Cláusula 20. Límite de responsabilidad

La responsabilidad total del Proveedor frente al Cliente por este contrato, incluidas las penalizaciones, no excederá el precio total, salvo en caso de dolo o culpa grave, de incumplimiento de la confidencialidad (cláusula 16) o de las obligaciones sobre datos personales (cláusula 17). El límite se aplica dentro de lo permitido por la ley colombiana.

## Cláusula 21. Terminación anticipada

21.1. **Por el Cliente**, por incumplimiento grave del Proveedor, que es cualquiera de estos: (a) alcanzar el tope de penalizaciones de la cláusula 19.3; (b) persistencia de defectos bloqueantes o mayores más de treinta (30) días hábiles después de la segunda revisión (cláusula 7.3); (c) incumplimiento de la confidencialidad o de las obligaciones sobre datos personales.

21.2. **Por el Proveedor**, por mora del Cliente superior a cuarenta y cinco (45) días calendario en un pago, o por incumplimiento reiterado de la cooperación de la cláusula 13 que impida avanzar.

21.3. **Procedimiento.** La parte cumplida notifica por escrito el incumplimiento y la otra tiene quince (15) días hábiles para subsanarlo. Si no lo subsana, la terminación se hace efectiva con una segunda notificación escrita. Las partes también pueden terminar de común acuerdo.

21.4. **Efectos.** El Cliente paga los servicios ya prestados: los Hitos aceptados y, del Hito en curso, un valor proporcional a los entregables de la EDT terminados y verificados, sin exceder el pago de ese Hito. El Proveedor entrega lo desarrollado y documentado hasta la fecha y, con el pago, se cede lo pagado conforme a la cláusula 15. Si la terminación se debe al incumplimiento del Proveedor, se descuentan las penalizaciones liquidadas. Siguen vigentes las cláusulas 15, 16, 17, 18 (por lo ya aceptado), 20, 22 y 23.

## Cláusula 22. Resolución de controversias

22.1. Las diferencias se tratan primero según el escalamiento de la cláusula 13.4.

22.2. **Conciliación.** Si no se resuelven, las partes acuden a conciliación ante un centro autorizado. Las partes disponen de un máximo de treinta (30) días calendario para procurar un acuerdo en esta etapa.

22.3. **Arbitraje.** Si la conciliación no logra un acuerdo, la controversia se resuelve mediante arbitraje en derecho. Las partes pueden acordar el centro, la sede y el número de árbitros. A falta de acuerdo se aplicarán las reglas de arbitraje vigentes en Colombia. El laudo será obligatorio.

## Cláusula 23. Ley aplicable y disposiciones generales

23.1. **Ley aplicable.** Este contrato se rige por las leyes de la República de Colombia.

23.2. **Cambios por escrito.** Toda modificación del contrato o de sus anexos consta por escrito firmado por los representantes legales (cláusula 12.3).

23.3. **Divisibilidad.** Si una cláusula es inválida o inexigible, las demás siguen siendo válidas.

23.4. **Cesión y subcontratación.** Ninguna parte cede el contrato sin el consentimiento escrito de la otra. El Proveedor puede subcontratar solo los Servicios Externos de la cláusula 10 y responde por ellos frente al Cliente.

23.5. **Independencia.** El personal del Proveedor no tiene vínculo laboral con el Cliente.

23.6. **Notificaciones.** Se envían por escrito a los correos y direcciones que cada parte indica al firmar: para el Cliente, el correo de contacto registrado en la solicitud de la licitación; para el Proveedor, el correo del coordinador registrado en la oferta.

23.7. **Anexos.** Forman parte del contrato el **Anexo 1** (entregables y criterios de aceptación) y el **Anexo 2** (trazabilidad de riesgos y cláusulas).

## Cláusula 24. Firmas

En constancia, las partes firman en Medellín, en dos ejemplares del mismo tenor.

| | EL CLIENTE | EL PROVEEDOR |
|---|---|---|
| Nombre | Representante legal | Coordinador del equipo |
| Rol | Por ProCertify S.A.S. | Por Grupo 27 Consultores de Software |
| Firma | | |
| Fecha | | |

---

# ANEXO 1 — Entregables y criterios de aceptación

Este anexo es la base para decidir si el producto cumple. Cada entregable corresponde a una hoja de la EDT del proyecto (`04b`) y está ligado a los RF y RNF de la Línea Base (issues `#12` a `#65`). Un entregable se acepta según la cláusula 7 cuando cumple **todos** sus criterios (aplicando para la Beta la regla única de las cláusulas 1.3, 8.1 y 11.4 y la sección C de este anexo).

## Módulos y requisitos funcionales por incremento

| Incremento | Módulo | RF (issue) |
|---|---|---|
| 1 — Beta (M3) | `[MOD-01]` Usuarios, registro y 2FA (`#2`) | RF-01 a RF-04 (`#12` a `#15`) |
| 1 — Beta (M3) | `[MOD-02]` Certificaciones y exámenes (`#3`) | RF-20 a RF-22 (`#45` a `#47`) |
| 1 — Beta (M3) | `[MOD-04]` Programación y presentación del examen (`#5`) | RF-29 a RF-32 (`#55` a `#58`) |
| 1 — Beta (M3) | `[MOD-05]` Sistema antifraude (`#6`) | RF-33 a RF-36 (`#59` a `#62`) |
| 1 — Beta (M3) | `[MOD-06]` Calificación y resultados (`#7`) | RF-12 a RF-15 (`#35` a `#38`) |
| 1 — Beta (M3) | `[MOD-07]` Certificados y verificación (`#8`) | RF-16 a RF-19 (`#39` a `#42`) |
| 1 — Beta (M3) | `[MOD-08]` Panel de administración y reportes (`#9`) | RF-25 a RF-28 (`#51` a `#54`) |
| 2 — Final (M4) | `[MOD-03]` Material de estudio (`#4`) | RF-23, RF-24 (`#48`, `#49`) |
| 2 — Final (M4) | `[MOD-09]` Soporte, reportes técnicos y apelaciones (`#10`) | RF-05 a RF-08 (`#16` a `#19`) |
| 2 — Final (M4) | `[MOD-10]` Pagos y comisiones (`#11`) | RF-09 a RF-11 (`#20` a `#22`) |

Total: 27 RF en el Incremento 1 y 9 RF en el Incremento 2. Doce RNF transversales se agrupan en `#1 [MOD-00]` (RNF-01 a RNF-12). De los seis específicos, RNF-13 y RNF-14 están en `#8 [MOD-07]`, RNF-15 en `#4 [MOD-03]`, RNF-16 y RNF-17 en `#6 [MOD-05]`, y RNF-18 en `#5 [MOD-04]`. La sección B describe su verificación.

## A. Entregables por Hito (EDT)

| EDT | Entregable | Requisitos y riesgos | Criterios de aceptación |
|---|---|---|---|
| **M1 — Pago 1** | | | |
| 1.1 | Línea base de gestión: plan de gestión del proyecto (PMP), contrato y registro de riesgos | RSG-05, RSG-11 | El PMP cubre cada sección de la ISO/IEC/IEEE 16326:2009 y declara sus brechas. El cronograma con los Hitos M1 a M4 está aprobado. El Registro de Riesgos contiene RSG-01 a RSG-17, cada uno con responsable, estrategia y plan de acción |
| 1.3 | Acuerdos y sandboxes de APIs | `RI-01`, `RI-02`, `RI-04`, `RI-05`; RSG-04, RSG-10 | Hay acuerdos firmados con niveles de servicio y penalizaciones del proveedor para cada servicio. Cada sandbox responde a una llamada de prueba. Los topes de consumo y alertas están configurados. Hay proveedor alterno identificado para `RI-01` y `RI-02`. El acuerdo de `RI-03` se exige según la cláusula 10.1 |
| **M2 — Pago 2** | | | |
| 1.2 | Infraestructura en la nube y CI (entornos de desarrollo y pruebas) | RNF-12 (`#34`), RSG-03 | Los entornos de desarrollo y pruebas están desplegados. El pipeline de CI ejecuta en cada integración las pruebas automatizadas y el análisis estático, demostrado con una ejecución sobre un cambio de prueba |
| 2.1 | Arquitectura de los 10 módulos | RNF-16 (`#63`), RNF-17 (`#64`); RSG-03, RSG-08, RSG-16 | El documento cubre MOD-01 a MOD-10. Cada RF y RNF se traza a un componente. El envío de video y eventos del antifraude es asíncrono y separado del flujo de preguntas. Consta la elección del SDK del antifraude, con al menos dos alternativas evaluadas frente a `RNF-16` y `RNF-17`. Consta la estrategia de autoescalado |
| 2.2 | Diseño técnico y de interfaz del Incremento 1, y Plan de Beta | RF-34 (`#60`), RF-35 (`#61`), RF-33 (`#59`), RNF-10 (`#32`); RSG-02, RSG-12, RSG-13, RSG-17 | El diseño cubre los 27 RF del Incremento 1 con matriz RF a diseño. La interfaz cumple WCAG 2.1 nivel AA (consta la elección entre dos librerías de componentes). El examen usa pantalla completa cuando el navegador lo permite, advierte al intentar cerrar y registra cada pérdida de foco (cláusula 9.1). Hay prueba previa de cámara y navegador, y gestos alternativos. El Plan de Beta (Usuarios Selectos, exámenes, duración y concurrencia máxima) está aprobado por el Cliente |
| **M3 — Pago 3** | | | |
| 2.3 | Microservicios MOD-01, 02, 04, 05, 06, 07 y 08 | 27 RF planificados (umbral M3: ≥ 26/36 HU); RNF-12 (`#34`) | Al menos 26 de las 27 HU planificadas del Incremento 1 (≥ 70 % de las 36 HU totales, cláusulas 1.3 y 8.1.a) están implementadas con pruebas unitarias, cubriendo los flujos principales de los cinco tipos de usuario (cláusula 8.2); cualquier HU planificada faltante (máximo una) queda registrada en el acta de M3 para entrega en el Incremento 2. La complejidad ciclomática es ≤ 12 por función o método en el análisis estático. No hay defectos bloqueantes conocidos |
| 2.4 | Plataforma integrada con `RI-01`, `RI-02`, `RI-04`, `RI-05` y `RI-06` | RF-02 (`#13`), RF-13 (`#36`), RF-35 (`#61`), RNF-06 (`#28`), RNF-11 (`#33`), RNF-16 (`#63`); RSG-08, RSG-12 | Cada integración funciona en el ambiente de la Beta. El 100 % de los inicios de sesión en cuentas protegidas usa 2FA, según la sección B. El acceso a la cámara funciona en Chromium, Firefox y Safari. La sobrecarga del antifraude es ≤ 300 ms medida con y sin antifraude. |
| 2.5 | Informe de verificación de RF y RNF de la Beta | RF del Incremento 1; RNF de la sección B; RSG-03, RSG-06, RSG-07 | El informe muestra el resultado de cada criterio verificable en Beta de las HU del Incremento 1 (planificadas: 27 RF; umbral mínimo M3: ≥ 26 de 36 HU resueltas en Beta según cláusulas 1.3 y 8.1.a, con los criterios diferidos de la sección C marcados expresamente) y la medición de los RNF de la sección B para M3. Incluye la matriz de trazabilidad, el resultado del piloto de calificación (cláusula 9.3), las pruebas de carga (cláusula 9.7) y las pruebas de desconexión simulada (`RNF-18`). Los defectos abiertos están clasificados |
| 2.6 | Beta validada | RF del Incremento 1; RSG-05 | Acta de aceptación según las cláusulas 1.3 y 8: al menos 26 de las 36 HU (≥ 70 %, de las 27 planificadas en el Incremento 1) resueltas en Beta —aplicando la sección C para los criterios diferidos al Incremento 2— y una cuenta operativa de cada uno de los cinco tipos de usuario (cláusula 8.2) |
| **M4 — Pago 4** | | | |
| 1.2 (ampliación) | Entorno final y datos de regresión | RNF-11, RNF-12; `#97 [ACT-15]` | El entorno final y los datos de regresión están preparados al cierre de `#97 [ACT-15]` (16 de abril de 2027), antes de la integración final |
| 1.3 (completamiento) | Acuerdo y sandbox de la pasarela `RI-03` | RSG-04, RSG-15; `#96 [ACT-14]` | Acuerdo y acceso verificados al cierre de `#96 [ACT-14]` (23 de abril de 2027), conforme a la cláusula 10.1 y antes de `#101 [ACT-19]` |
| 3.1 | Ajustes de la Beta y diseño del Incremento 2 | RF-05 a RF-11, RF-23, RF-24; RSG-01 | Los defectos bloqueantes y mayores de la Beta están corregidos (y, si se usó el margen de la cláusula 8.1.a, la HU diferida del Incremento 1 queda incorporada en el plan del Incremento 2). Los ajustes pedidos están clasificados como defecto o cambio de alcance. La sensibilidad del antifraude está ajustada con los casos de la Beta. El diseño de `[MOD-03]`, `[MOD-09]` y `[MOD-10]` cubre los 9 RF, incluido el flujo de apelaciones que sustituye el procedimiento manual de la cláusula 11 |
| 3.2 | Módulos MOD-03, MOD-09 y MOD-10 | RF-23 y RF-24 (`#48`, `#49`), RNF-15 (`#50`); RF-05 a RF-08 (`#16` a `#19`); RF-09 a RF-11 (`#20` a `#22`) | Los 9 RF están implementados con pruebas. Se rechaza todo archivo de material de 100 MB o más en menos de 2 s y antes de completar la transferencia. Cada tipo de apelación (`RF-06`, `RF-07`) y el acceso confidencial del administrador (`RF-08`, `RNF-17`) cumplen sus criterios |
| 3.3 | Integración de la pasarela `RI-03` | RF-09 a RF-11; RNF-05 (`#27`); RSG-15 (`#74`) | El acuerdo y sandbox de `RI-03` están verificados desde el cierre de `#96 [ACT-14]` (23 de abril de 2027). El pago redirige a la pasarela con el valor exacto, la transacción aprobada habilita el acceso y la rechazada no genera cargos duplicados. La comisión se calcula y se desglosa, y se prueba con casos límite. El historial de pagos, comisiones y dispersiones es consultable. Toda comunicación con datos sensibles usa TLS 1.3 |
| 3.4 | Verificación integral y regresión | 36 RF; RNF-01 a RNF-18; RSG-03, RSG-08 | El informe muestra el cumplimiento del 100 % de los criterios de los 36 RF, incluidos los criterios diferidos de la sección C, y la medición de los RNF según la sección B. Las cinco pruebas de carga de M4 cumplen el protocolo de `#24 [RNF-02]` de la sección B. No hay defectos bloqueantes ni mayores abiertos |
| 3.5 | Versión final validada | 36 RF; RNF-07 (`#29`), RNF-08 (`#30`), RNF-09 (`#31`) | Los Usuarios Selectos validan la Versión Final: 36 de 36 HU resueltas, puntaje promedio ≥ 80 en la encuesta SUS, tasa de éxito en tareas principales > 80 % y ≥ 85 % de usuarios de cada perfil con 4 o 5 estrellas tras 1 hora de uso |
| 4.1 | Documentación técnica y de usuario | RNF-12 (`#34`) | El 100 % de los módulos tiene documentación técnica actualizada. Hay manual de usuario por cada tipo de usuario, guía de despliegue y operación, listado de licencias de terceros (cláusula 15.4) y traspaso de las cuentas de los Servicios Externos (cláusula 6.5) |
| 4.2 | Acta de aceptación y cierre | 36 RF; 18 RNF | Acta firmada con 36 de 36 HU resueltas y los defectos menores listados, con la cesión de derechos patrimoniales (cláusula 15.1) y la fecha de inicio de la garantía (cláusula 18.1). Se documentan las lecciones aprendidas |

## B. Verificación de los RNF

M3 es la verificación de la Beta (EDT 2.5) y M4 la de la Versión Final (EDT 3.4 y 3.5).

| RNF (issue) | Umbral | Método de verificación | Hito |
|---|---|---|---|
| `#23 [RNF-01]` | Carga de página ≤ 2 s con descarga > 20 Mbps | Medición de carga de las páginas principales de cada tipo de usuario | M3, M4 |
| `#24 [RNF-02]` | Respuesta ≤ 2 s (percentil 95) y errores de servidor < 1 % al escalar | En M3 se prueba con la concurrencia máxima acordada en el Plan de Beta. En M4 se hacen cinco repeticiones. Cada una debe sostener ≥ 500 usuarios concurrentes durante 30 minutos, con 80 % en examen y 20 % en consultas, y cumplir ambos umbrales. | M3, M4 |
| `#25 [RNF-03]` | Disponibilidad mensual ≥ 99,9 % sin mantenimientos programados | Monitoreo configurado en M3; medición durante la Beta y las pruebas (cláusula 7.4) | M3 (configuración), M4 (medición del período) |
| `#26 [RNF-04]` | MTBF ≥ 1000 h y MTTR < 43 minutos por incidente | Registro de incidentes desde la Beta y simulacros de falla y recuperación antes de M4 (cláusula 7.4) | M3 (registro), M4 (simulacros) |
| `#27 [RNF-05]` | 100 % de las comunicaciones con datos sensibles en TLS 1.3 | Revisión de la configuración TLS de todos los puntos de acceso | M3, M4 |
| `#28 [RNF-06]` | 100 % de inicios de sesión en cuentas protegidas con 2FA (`RI-04`) | Se prueban todas las vías de inicio de sesión en cuentas protegidas. Esto incluye todas las cuentas humanas: candidato, administrador, organismo de certificación, institución educativa y empresa externa. | M3, M4 |
| `#29 [RNF-07]` | SUS promedio ≥ 80 | El Cliente designa al menos una persona por cada tipo de usuario (cláusula 13.1.b). Tras completar las tareas de M4, se recoge una encuesta SUS completa por Usuario Selecto y se calcula el promedio de sus puntajes individuales. El informe registra cuántos respondieron por perfil. | M4 |
| `#30 [RNF-08]` | Éxito en tareas principales > 80 % | Se observan las tareas de 8.2 y las incorporadas a cada perfil en el Incremento 2, como publicar material de estudio (institución educativa), presentar apelaciones (candidato) y resolverlas (administrador). Se registra el resultado de cada tarea y se divide el número de tareas completadas con éxito por el total de tareas asignadas. Se reporta el resultado global y por perfil. | M4 |
| `#31 [RNF-09]` | ≥ 85 % por perfil con 4 o 5 estrellas tras 1 hora | Encuesta automática de `RF-04` a los Usuarios Selectos | M4 |
| `#32 [RNF-10]` | 100 % WCAG 2.1 nivel AA y 100 % de instrucciones sonoras con texto | Evaluación de accesibilidad y validación con una persona con discapacidad | M3, M4 |
| `#33 [RNF-11]` | Flujos críticos sin fallos bloqueantes en Chromium, Firefox y Safari | Pruebas de los flujos críticos en los tres navegadores | M3, M4 |
| `#34 [RNF-12]` | Complejidad ciclomática ≤ 12; 100 % de módulos documentados | Análisis estático en CI; revisión de la documentación | M3 (complejidad), M4 (documentación) |
| `#43 [RNF-13]` | ≤ 3 clics hasta ver titular, certificación, fecha y vigencia | Prueba del flujo de verificación de la empresa | M3, M4 |
| `#44 [RNF-14]` | Códigos únicos (0 colisiones); rechazo del 100 % de códigos alterados o inexistentes | Pruebas de emisión y de verificación con códigos alterados | M3, M4 |
| `#50 [RNF-15]` | Aceptar archivos de material < 100 MB. Rechazar archivos ≥ 100 MB en < 2 s, antes de completar la transferencia. | Probar archivos por debajo, justo en el límite y por encima de 100 MB, con registro del tiempo y los bytes transferidos. | M4 |
| `#63 [RNF-16]` | Sobrecarga del antifraude ≤ 300 ms; total < 2 s | Desde el primer prototipo, emparejar mediciones con y sin antifraude por tipo de operación (carga inicial o transición) y escenario. Registrar máximos y excedencias. La aceptación exige cero excedencias de ambos límites. | M3, M4 |
| `#64 [RNF-17]` | 100 % de accesos no autorizados a registros antifraude rechazados y 100 % de accesos registrados | Pruebas de control de acceso por rol | M3, M4 |
| `#65 [RNF-18]` | Pérdida máxima de respuestas ≤ 5 s | Pruebas de desconexión simulada | M3, M4 |

## C. Criterios diferidos de la Beta (cláusula 11.4)

Estos criterios dependen de `[MOD-09]` o de `[MOD-10]`, que se entregan en el Incremento 2. En la Beta no impiden contar su HU como **resuelta en Beta** (cláusulas 1.3 y 8.1.a) y se verifican obligatoriamente en la regresión de M4 (EDT 3.4).

| HU (issue) | Criterio diferido | Tratamiento en la Beta |
|---|---|---|
| RF-12 (`#35`) | Criterio 3: el estado «Anulado por fraude» habilita al candidato a apelar | Se verifica el estado y la nota 0; la apelación se tramita por la cláusula 11 |
| RF-13 (`#36`) | Criterio 3: el porcentaje de compatibilidad queda como respaldo para la apelación | Se verifica el registro del porcentaje; la apelación se tramita por la cláusula 11 |
| RF-14 (`#37`) | Criterio 3: enlace directo al flujo de apelación | La interfaz muestra la instrucción de la vía manual en lugar del enlace |
| RF-15 (`#38`) | Criterio 4: la apelación resuelta modifica la calificación | Los casos de la Beta los resuelve el administrador por la cláusula 11 |
| RF-16 (`#39`) | Criterio 1, parte «tras una apelación favorable» | Se verifica la emisión por estado Aprobado |
| RF-19 (`#42`) | Criterio 2: la apelación resuelta dispara la emisión del certificado | Se verifica solo la actualización por vigencia |
| RF-29 (`#55`) | Criterio 1, parte «pagada si tiene costo» (`RF-09`) | En la Beta las certificaciones no tienen cobro (cláusula 4.4) |
| RF-36 (`#62`) | Criterio 3: apelar (`RF-06`) y acceso del administrador que resuelve (`RF-08`) | Se verifica la consulta del resultado, la disponibilidad restringida de los registros (`RNF-17`) y la vía manual de la cláusula 11 |

---

# ANEXO 2 — Trazabilidad entre riesgos y cláusulas

Nivel = probabilidad × impacto (`05a`, sección 2.4).

| Riesgo | Nivel | Cláusulas que lo tratan |
|---|---|---|
| `#66 [RSG-01]` Falsos positivos o fraudes no detectados del antifraude | 6 (alto) | 9.2, 11 |
| `#67 [RSG-02]` El cliente o el organismo rechaza el alcance de la supervisión, o un navegador omite una pérdida de foco | 6 (alto) | 9.1 |
| `#79 [RSG-03]` Picos de carga en fechas de examen | 6 (alto) | 6.4, 9.7, Anexo 1 (`RNF-02`, `RNF-03`) |
| `#80 [RSG-04]` Retraso o cambio de condiciones de un proveedor externo | 6 (alto) | 10.1 a 10.4, 19.4 |
| `#75 [RSG-05]` Estimaciones optimistas que impiden llegar a la beta con el 70 % de las HU | 6 (alto) | 8, 14.4, 19.4 |
| `#68 [RSG-06]` Pérdida de conexión durante el examen | 6 (alto) | 9.6 |
| `#76 [RSG-07]` Calificaciones injustas de respuestas abiertas por la IA | 6 (alto) | 9.3, 11 |
| `#69 [RSG-08]` El antifraude supera los 300 ms | 4 (medio) | 9.7, Anexo 1 (`RNF-16`) |
| `#71 [RSG-09]` Fuga o acceso indebido a imágenes y registros biométricos | 3 (medio) | 16, 17 |
| `#77 [RSG-10]` Costo por uso de las APIs externas supera el presupuesto | 4 (medio) | 5.1, 6 |
| `#72 [RSG-11]` Cambios de alcance después de aprobada la línea base | 4 (medio) | 12 |
| `#70 [RSG-12]` La cámara o los permisos del navegador fallan | 4 (medio) | 9.4 |
| `#73 [RSG-13]` Candidatos con discapacidad no pueden hacer los gestos | 4 (medio) | 9.5, 13.1.b |
| `#81 [RSG-14]` Conocimiento concentrado en pocas personas del equipo | 4 (medio) | 14.3, 19.4 |
| `#74 [RSG-15]` Errores en comisiones o dispersión de pagos | 3 (medio) | 10.6 |
| `#78 [RSG-16]` Oportunidad: SDK maduros de reconocimiento facial y de movimiento | 4 (medio) | 10.5 |
| `#82 [RSG-17]` Oportunidad: librería de componentes React accesibles | 4 (medio) | 10.5 |

---

# Lista de verificación del contrato

La diap. 38 de la clase propone cinco puntos para revisar cualquier contrato de desarrollo de software (actividad de verificación del contrato de la norma). Dónde se cumple cada uno:

| Punto de la diap. 38 | Dónde se cumple |
|---|---|
| El proveedor tiene la **capacidad** de cumplir los requisitos | Cláusula 14.2 (declaración de capacidad); 14.3 y 14.4 (equipo y estimación, RSG-14 y RSG-05); Anexo 1, EDT 1.1 (PMP y cronograma aprobados) y 1.3 (acuerdos con proveedores) |
| Los requisitos son **coherentes** y cubren las necesidades del usuario | Cláusula 1.2 (Línea Base de 36 RF y 18 RNF); 3.3 (prelación entre documentos); 3.4 (declaración del Cliente y vía para ambigüedades); 9 (requisitos con limitaciones técnicas, como la detección de pérdida de foco); Anexo 1, módulos y secciones A y B |
| Hay procedimientos para manejar **cambios** en los requisitos y para **escalar problemas** | Cláusula 12 (control de cambios, RSG-11); 13.4 (escalamiento en tres niveles); 22 (conciliación y arbitraje) |
| Están definidas la **cooperación**, la **propiedad**, la **garantía**, los **derechos de autor** y la **confidencialidad** | Cláusula 13 (cooperación del Cliente); 15 (propiedad y derechos de autor); 18 (garantía); 16 y 17 (confidencialidad y datos personales, Ley 1581 de 2012) |
| Existen **criterios y procedimientos de aceptación** | Cláusula 7 (procedimiento y plazos); 8 (aceptación de la Beta); 11 (contingencia de la Beta); Anexo 1, secciones A, B y C (criterios por entregable) |

Correspondencia con la estructura de la clase (diap. 40 a 43):

| Grupo de la clase | Dónde se cumple |
|---|---|
| Identificación (partes y preámbulo), diap. 40 | Encabezado, «Identificación de las partes» y «Preámbulo» |
| Qué se entrega (objeto, alcance y Anexo 1), diap. 40 | Cláusulas 1 a 3; Anexo 1 |
| Tiempo y dinero (plazos por fase y pagos ligados a hitos), diap. 40 | Cláusulas 4 a 6 |
| Propiedad (cesión de derechos patrimoniales y derechos morales), diap. 41 | Cláusula 15 |
| Calidad (confidencialidad, garantía y soporte, penalizaciones, terminación), diap. 42 | Cláusulas 7 a 11, 16 a 21 |
| Conflictos (disputas, ley aplicable, disposiciones generales y firmas), diap. 43 | Cláusulas 22 a 24 |
