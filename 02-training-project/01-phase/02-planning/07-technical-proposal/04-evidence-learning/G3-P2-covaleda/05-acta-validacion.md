# B5 · Acta de Validación con Contraparte, Sugerencias y Ajustes (`Variante C`)

**Proyecto Formativo:** Nuvora — Plataforma Transaccional Gastronómica (Caso: C.C. San Pedro Plaza, Neiva)  
**Programa:** Tecnología en Análisis y Desarrollo de Software (ADSO) · Ficha `3413974`  
**Autor / Proponente:** `@covaleda402`  
**Actividad:** Guía 3 · Producto 2 (`G3-P2-covaleda`) · Competencia `220501094` (RAP `593061` · Criterios `C5` y `C6`)  
**Estado Actual:** **`[VALIDADA Y CONFIRMADA EN GOOGLE MEET (2026-12-03) Y GITHUB ISSUE #1 POR @MAET211]`**

---

> ### Constancia de Sesión (`Rubricas_G3.md` `C4` y `C5`)
> - La exposición y validación técnica/comercial (`04-presentacion-contraparte.md` + `03-propuesta-tecnica-v1.0.md` + `02-presupuesto-sw-hw.xlsx`) se ejecutó por videollamada Google Meet (sala **`tev-tvev-kej`**) el **`2026-12-03`** en la sesión **`00:00–01:15 COT`** (exposición Nuvora registrada entre `00:39` y `00:52 COT`, anterior al cierre `2026-12-05 06:00 a. m. COT`), con participación de `@covaleda402` y `@MAET211`.
> - La contraparte (`@MAET211`) ratificó formalmente por escrito las observaciones `SUG-01` a `SUG-04` y aprobó la versión `v1.1` mediante el **[GitHub Issue #1](https://github.com/covaleda402/ADSO-3413974/issues/1)** publicado el **`2026-12-04 00:06 COT`** (`2026-12-04T05:06:47Z`).

---

## 1. Datos de la Sesión de Validación

| Campo Obligatorio (`C5`) | Registro Verificado |
|---|---|
| **Fecha y hora de la reunión** | **`2026-12-03 · 00:00–01:15 COT`** *(sala Google Meet `tev-tvev-kej`; exposición Nuvora `00:39–00:52 COT` — anterior al cierre `2026-12-05 06:00 a. m.`)* |
| **Medio de realización** | **Videollamada Google Meet (`tev-tvev-kej`)** + **Confirmación escrita en [GitHub Issue #1](https://github.com/covaleda402/ADSO-3413974/issues/1)** |
| **Autor / Proponente (`Nuvora v1.0`)** | `@covaleda402` |
| **Contraparte / Cliente *(distinta del autor)*** | **`@MAET211`** *(Rol: Administrador C.C. San Pedro Plaza — proyecto par SIGMAVITAL SGA)* |
| **Documentos expuestos y revisados** | [`03-propuesta-tecnica-v1.0.md`](./03-propuesta-tecnica-v1.0.md) (`v1.0`), [`03-diagrama-despliegue-ajustado.svg`](./03-diagrama-despliegue-ajustado.svg), [`02-presupuesto-sw-hw.xlsx`](./02-presupuesto-sw-hw.xlsx), [`01-analisis-comparativo-proveedores.xlsx`](./01-analisis-comparativo-proveedores.xlsx), [`04-presentacion-contraparte.md`](./04-presentacion-contraparte.md) y [`06-contrato-tor-ans.md`](./06-contrato-tor-ans.md) |

---

## 2. Registro de Sugerencias y Objeciones de la Contraparte (`4` Clasificadas)

*(Matriz de acuerdos consensuados y confirmados por escrito por `@MAET211` en el [Issue #1](https://github.com/covaleda402/ADSO-3413974/issues/1) antes del push definitivo `v1.1`)*:

| ID | Sugerencia / Objeción de la Contraparte (`@MAET211`) | Requisito Verificable Resultante | Clasificación | Justificación Técnica / Comercial | Prioridad | Impacto en Costo (`COP`) y Plazo (`Días`) |
| :---: |---|---| :---: |---| :---: |---|
| **SUG-01** | Consolidar saneamiento documental en `B1` (`3,25 / 4,05 / 3,05` exactos de `=SUMPRODUCT`), ruta crítica real `T1→T2→T5→T6→T7→T9→T10→T11→T12` en `B6`, nota de transición `G2→G3` (`WCAG 2.1→2.2`, `< 3 s → <= 5 s`) y nota de redondeo de `$1 COP` en IVA `36m`. | Mantener consistencia exacta al peso y al día entre `A6`, `B1`, `B2`, `B3` y `B6` bajo Control de Exactitud de `Rubricas_G3.md`. | **Aceptada** *(Saneamiento aplicado)* | Elimina discrepancias de transcripción sin modificar el alcance ni los costos base del proyecto. | Alta | **Costo:** `$0 COP` · **Plazo:** `0 días` |
| **SUG-02** | Bajar tiempo de respuesta de soporte severidad `S2` en franja pico (`viernes–domingo 12:00 m.–8:00 p. m.`) de `<= 4 h` a `<= 2 h` e incluir exportación **CSV semanal consolidada por las `3` zonas** en consola Admin sin costos abiertos. | Modificar `ANS-03` (`S2 <= 2 h` en pico vie–dom `12:00 m.–8:00 p. m.`) e incorporar `ToR-09` (endpoint de exportación CSV por zonas Norte/Central/Sur). | **Negociada** *(Ajuste Técnico #1)* | Se implementa mediante alertas automáticas por webhook cubiertas dentro de las `12 h/mes` de `OP-01` y usando `2 días` de la holgura de `8 días` de `T8`. | Alta | **Costo:** `$0 COP` · **Plazo:** `0 días` en ruta crítica (`60 d`) |
| **SUG-03** | Reducir ventana nocturna de mantenimiento `ANS-01` de `2 h` (`02:00–04:00`) a `1 h` (`02:30–03:30 a. m.`) para no chocar con cron de backup S3 (`03:00 a. m.`), y facturar la operación recurrente (`Mes 4–12`) mes vencido. | Ajustar ventana `ANS-01` a `02:30–03:30 a. m.` (`1 h`) y pactar en Cláusula `5` facturación mes vencido para `Meses 4–12`, manteniendo hitos `30/40/30 %` sobre desarrollo inicial. | **Negociada** *(Ajuste Técnico #2)* | Mejora flujo de caja del cliente dentro de la Posición Mínima (`B4`) y minimiza riesgo operativo nocturno sin elevar el valor contractual. | Alta | **Costo:** `$0 COP` (Año 1 se mantiene en `$81.939.949` c/IVA) · **Plazo:** `0 días` |
| **SUG-04** | Incluir pasarela de pagos en línea (`PSE/Nequi`) y módulo de domicilios con seguimiento dentro del mismo presupuesto (`$81,9M`) y plazo (`12 semanas`). | Solicitud formal de integración transaccional bancaria (`PSE/Nequi`) y logística de repartidores en Fase 1 (`Año 1`) sin adición de valor ni plazo. | **Rechazada** *(Obligatoria `C6`)* | Rompe delimitación `E1` heredada de `G1/G2` (canje presencial sin recaudo), exige certificación PCI/PSE y webhooks bancarios, suma `~+30 días hábiles` (`+6 sem.`) desbordando `60 d` y añade `+$15M–$20M COP` fuera de `R1..R5`. Se ofrece como **Fase 2**. | Baja *(Fase 2)* | **Rechazada:** evita `+30 d` y `+$15M–$20M COP` |

---

## 3. Resumen de Parámetros Técnicos Ajustados (`v1.0 → v1.1`)

| # | Parámetro Modificado | Valor Antes (`v1.0`) | Valor Después (`v1.1`) | Origen | Impacto Cuantificado (Costo / Plazo / Riesgo) | Propagación (`C6`) |
| :---: |---|---|---|---|---|---|
| **1** | **Respuesta soporte `S2` en pico + reporte CSV zonas** | `<= 4 h` (`L–D 08:00–22:00`) · Analítica en consola sin exportación CSV semanal | **`<= 2 h` en pico (`vie–dom 12:00 m.–8:00 p. m.`)** · `<= 4 h` resto de horario + **CSV semanal `3` zonas** | `SUG-02` | **`$0 COP`** (alertas webhook dentro de `12 h/m` de `OP-01`) · **`0 días`** sobre ruta crítica (`2 d` de `H=8 d` en `T8`) · Mitiga riesgo de congestión fin de semana (`R3`) | [`07-propuesta-tecnica-v1.1.md`](./07-propuesta-tecnica-v1.1.md) (`AJ-01`) y [`06-contrato-tor-ans.md`](./06-contrato-tor-ans.md) (`ToR-09`, `ANS-03`) |
| **2** | **Ventana nocturna `ANS-01` + forma de facturación operativa (`Mes 4–12`)** | Mantenimiento `02:00–04:00 a. m.` (`2 h`) · Operación sin cláusula explícita mes vencido | **Mantenimiento `02:30–03:30 a. m.` (`1 h`)** + **facturación mes vencido (`Meses 4–12`)** manteniendo `30/40/30 %` inicial | `SUG-03` | **`$0 COP`** (Año 1 se conserva en `$81.939.949` c/IVA) · **`0 días`** · Reduce ventana nocturna de riesgo y alinea con cron S3 `03:00 a. m.` | [`07-propuesta-tecnica-v1.1.md`](./07-propuesta-tecnica-v1.1.md) (`AJ-02`), [`06-contrato-tor-ans.md`](./06-contrato-tor-ans.md) (`Cláusula 5`, `ANS-01`) |
| **3** | **Exactitud documental `B1` / `B6` / `B2`** | Desfase de texto en `B1` (`3,15/3,90/3,20`), omisión de `T5` en `B6` #6 y notas implícitas | **`3,25 / 4,05 / 3,05`** exactos, ruta **`T1→T2→T5→...→T12`**, nota `G2→G3` y nota IVA `+$1 COP` a `36m` | `SUG-01` | **`$0 COP` · `0 días`** · Elimina errores materiales bajo Control de Exactitud | [`01-analisis-comparativo-proveedores.md`](./01-analisis-comparativo-proveedores.md), [`02-presupuesto-sw-hw.md`](./02-presupuesto-sw-hw.md), [`06-contrato-tor-ans.md`](./06-contrato-tor-ans.md) y `B7` |

---

## 4. Confirmación por Escrito de la Contraparte (`@MAET211`)

- **`[x]` Presentación `v1.0` realizada:** `2026-12-03 · 00:00–01:15 COT` vía Google Meet (sala `tev-tvev-kej`; exposición Nuvora `00:39–00:52 COT` · `@covaleda402` ↔ `@MAET211`).
- **`[x]` Enlace de confirmación escrita en GitHub Issue:** [**`Issue #1` en `covaleda402/ADSO-3413974`**](https://github.com/covaleda402/ADSO-3413974/issues/1) (`https://github.com/covaleda402/ADSO-3413974/issues/1` — publicado por **`@MAET211`** el `2026-12-04 00:06 COT` / `2026-12-04T05:06:47Z`).

> *Confirmación oficial publicada por `@MAET211` en `Issue #1` (`2026-12-04T05:06:47Z`):*  
> *“Confirmo que en calidad de contraparte real (`@MAET211` — Administrador C.C. San Pedro Plaza) revisé por Google Meet (sala `tev-tvev-kej`) la presentación y propuesta técnica Nuvora `v1.0` (`Variante C`) de `@covaleda402` en la sesión del `2026-12-03` (`00:00` a `01:15 COT`), y entrego formalmente las observaciones acordadas para su registro en el acta (`B5`) y emisión de la versión `v1.1`... Apruebo los ajustes acordados para la emisión de la versión definitiva `v1.1` manteniendo el valor Año 1 en `$81.939.949 COP` IVA incluido en `12` semanas.”*
