# Paso 4.4 — Modelo de Ciclo de Vida

Definición formal del modelo de ciclo de vida de ProCertify, a partir del mapa de procesos del Paso 3 (`03a-Mapa-Procesos-Caracterizacion` y `docs/mapa-procesos.md`).

## Modelo seleccionado

**Ciclo de vida incremental con dos incrementos.**

| Incremento | Entrega | Módulos | RF | Cobertura |
|---|---|---|---|---|
| 1 | Versión beta, mes 3 | `[MOD-01]` Usuarios y 2FA, `[MOD-02]` Certificaciones y exámenes, `[MOD-04]` Programación y presentación del examen, `[MOD-05]` Antifraude, `[MOD-06]` Calificación y resultados, `[MOD-07]` Certificados y verificación, `[MOD-08]` Panel de administración y reportes | 27 de 36 | 75 % |
| 2 | Versión final, mes 6 | `[MOD-03]` Material de estudio, `[MOD-09]` Soporte, reportes técnicos y apelaciones, `[MOD-10]` Pagos y comisiones | 9 de 36 | 100 % acumulado |

Los RNF transversales de `[MOD-00]` (rendimiento, disponibilidad, seguridad, usabilidad, accesibilidad, compatibilidad y mantenibilidad) se cumplen desde el Incremento 1 y se vuelven a verificar en el Incremento 2.

## Orden y relación entre los procesos seleccionados

Cada incremento recorre en orden los siete procesos clave del mapa de procesos. Cada proceso empieza cuando el anterior entrega su salida, que es la entrada del siguiente:

1. **6.4.2 Definición de necesidades y requisitos de los interesados.** Entrega la línea base de `[RF]` y `[RNF]` del incremento. En el Incremento 1 es la línea base aprobada en el Paso 2; en el Incremento 2 se revisan los requisitos de `[MOD-03]`, `[MOD-09]` y `[MOD-10]` con los ajustes que dejó la validación de la beta.
2. **6.4.4 Definición de la arquitectura.** Se ejecuta completa en el Incremento 1 y cubre los diez módulos, para que el Incremento 2 solo agregue microservicios sin rehacer la arquitectura. En el Incremento 2 se confirma que los módulos nuevos encajan en ella.
3. **6.4.5 Definición del diseño.** Diseña en detalle solo los módulos del incremento.
4. **6.4.7 Implementación.** Construye los módulos diseñados, con sus pruebas unitarias.
5. **6.4.8 Integración.** Une los microservicios nuevos con los existentes y con los servicios externos del incremento: IA, antifraude, 2FA y correo en el Incremento 1; pasarela de pagos en el Incremento 2.
6. **6.4.9 Verificación.** Comprueba los criterios de aceptación de los RF del incremento y las métricas de los RNF. Si encuentra defectos, el trabajo vuelve a 6.4.7 (realimentación correctiva).
7. **6.4.11 Validación.** En el Incremento 1 es la prueba de la beta con usuarios selectos: los interesados crean una cuenta de cada tipo de usuario y se exige el 70 % de las historias de usuario resueltas (`01`, sección 3). Su visto bueno cierra el Incremento 1, y los ajustes que pida entran como insumo de 6.4.2 en el Incremento 2. En el Incremento 2, la validación da la aceptación final del cliente.

Los procesos **estratégicos** y **de apoyo** no siguen esta secuencia: acompañan a los dos incrementos de principio a fin.

- **6.3.1 Planificación** fija las fechas de cada incremento. **6.3.2 Evaluación y control** revisa el avance en los dos hitos (beta y final). **6.3.4 Gestión de riesgos** revisa los riesgos al empezar cada incremento. **6.1.2 Suministro** entrega la beta y la versión final al cliente.
- **6.1.1 Adquisición** debe tener contratados los servicios externos antes de que 6.4.8 los integre: IA, antifraude, 2FA y correo antes del mes 3, y la pasarela de pagos antes del mes 6. **6.3.5 Gestión de la configuración** mantiene la línea base de cada incremento. **6.3.8 Aseguramiento de la calidad** revisa los productos de cada proceso. **6.2.2 Gestión de la infraestructura** tiene listo el entorno de pruebas antes de 6.4.8 y el de la beta antes de 6.4.11.

**Consecuencia del orden elegido:** como `[MOD-10]` llega en el Incremento 2, en la beta las certificaciones se habilitan sin cobro. Y como `[MOD-09]` también llega en el Incremento 2, las apelaciones a los cierres por fraude (`RF-06`) solo están disponibles en la versión final.

## Justificación

- **Los requisitos son estables.** El modelo incremental parte de que no hay incertidumbre en los requisitos iniciales, y ProCertify tiene una línea base de 36 RF y 18 RNF, cada uno con criterios de aceptación o métrica. Por eso no hacen falta los prototipos sucesivos del modelo evolutivo ni las vueltas del modelo en espiral.
- **El modelo verbal ya pide dos entregas.** La beta a los 3 meses y la versión final a los 6 meses (`01`, sección 3) son exactamente dos incrementos, y el visto bueno de la beta (70 % de historias de usuario) es el criterio que cierra el primero.
- **Construir un sistema pequeño primero es menos riesgoso.** El Incremento 1 contiene el flujo completo de certificación: registro, examen con antifraude, calificación y certificado. Es la parte de mayor riesgo técnico y la que más valor tiene para el cliente (`N-01` a `N-04`); los módulos de menor riesgo quedan para el Incremento 2.
- **El panel de administración va en la beta.** Sin `[MOD-08]`, los organismos de certificación y las instituciones educativas no pueden ser validados por un administrador antes de publicar (`RF-01`, `RF-25`), y la beta exige una cuenta de cada tipo de usuario.
- **Los servicios externos se integran por partes.** La arquitectura de microservicios permite agregar módulos sin rehacer los existentes, y se integra primero lo indispensable para el examen (IA, antifraude, 2FA y correo) y después la pasarela de pagos.
- **Un modelo lineal o en V no sirve aquí.** Entregarían el sistema completo una sola vez, al final, y no cumplirían la beta del mes 3.

## Diagrama del modelo de ciclo de vida

![Modelo de ciclo de vida incremental de ProCertify](images/04c-ciclo-vida.png)

<details>
<summary>Código fuente del diagrama (Mermaid)</summary>

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 1000}}}%%
flowchart TB
    INI(["Línea base de requisitos<br/>36 RF · 18 RNF"])

    subgraph I1["INCREMENTO 1 · Versión beta (mes 3) · MOD-01, 02, 04, 05, 06, 07, 08 · 27 RF (75 %)"]
        direction LR
        A1["6.4.2<br/>Requisitos"] --> A2["6.4.4<br/>Arquitectura<br/>(10 módulos)"] --> A3["6.4.5<br/>Diseño"] --> A4["6.4.7<br/>Implementación"] --> A5["6.4.8<br/>Integración<br/>(IA, antifraude, 2FA, correo)"] --> A6["6.4.9<br/>Verificación"] --> A7["6.4.11<br/>Validación beta<br/>(≥ 70 % HU)"]
        A6 -. "Defectos" .-> A4
    end

    subgraph I2["INCREMENTO 2 · Versión final (mes 6) · MOD-03, 09, 10 · 9 RF (100 %)"]
        direction LR
        B1["6.4.2<br/>Requisitos<br/>+ ajustes beta"] --> B2["6.4.5<br/>Diseño"] --> B3["6.4.7<br/>Implementación"] --> B4["6.4.8<br/>Integración<br/>(pasarela de pagos)"] --> B5["6.4.9<br/>Verificación"] --> B6["6.4.11<br/>Validación<br/>aceptación final"]
        B5 -. "Defectos" .-> B3
    end

    FIN(["ProCertify completo<br/>entregado al cliente"])

    INI --> I1
    I1 == "Visto bueno de la beta" ==> I2
    I2 --> FIN
    FIN ~~~ TR

    TR["Durante los dos incrementos<br/>Estratégicos: 6.1.2 Suministro · 6.3.1 Planificación · 6.3.2 Evaluación y control · 6.3.4 Riesgos<br/>Apoyo: 6.1.1 Adquisición · 6.3.5 Configuración · 6.3.8 Aseguramiento de la calidad · 6.2.2 Infraestructura"]

    classDef cla fill:#dcfce7,stroke:#15803d,color:#0f172a
    classDef ext fill:#f1f5f9,stroke:#475569,color:#0f172a
    classDef tr fill:#dbeafe,stroke:#1d4ed8,color:#0f172a
    class A1,A2,A3,A4,A5,A6,A7,B1,B2,B3,B4,B5,B6 cla
    class INI,FIN ext
    class TR tr
    style I1 fill:#f0fdf4,stroke:#15803d
    style I2 fill:#f0fdf4,stroke:#15803d
```

</details>
