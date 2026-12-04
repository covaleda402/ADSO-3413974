# B7 · Propuesta Técnica Ajustada — Versión `1.1` y Control de Cambios (`Variante C`)

**Proyecto Formativo:** Nuvora — Plataforma Transaccional Gastronómica (Caso: C.C. San Pedro Plaza, Neiva)  
**Programa:** Tecnología en Análisis y Desarrollo de Software (ADSO) · Ficha `3413974`  
**Autor / Proponente:** `@covaleda402`  
**Actividad:** Guía 3 · Producto 2 (`G3-P2-covaleda`) · Competencia `220501094` (RAP `593061` · Criterio `C6`)  
**Versión:** `v1.1` *(Definitiva — Validada en Meet `2026-12-03` y confirmada en [Issue #1](https://github.com/covaleda402/ADSO-3413974/issues/1) por `@MAET211`)* · **Fecha:** `2026-12-04` *(sesión de validación `2026-12-03`)*  
**Documento Base:** [`03-propuesta-tecnica-v1.0.md`](./03-propuesta-tecnica-v1.0.md) (`v1.0`) y [`03-propuesta-tecnica-v1.0.pdf`](./03-propuesta-tecnica-v1.0.pdf)

---

> ### Trazabilidad con el Acta `B5` (`Rubricas_G3.md` `C5` y `C6`)
> Esta versión `1.1` propaga los ajustes técnicos y comerciales validados en Google Meet (sala `tev-tvev-kej`) el **`2026-12-03` (`00:00–01:15 COT`)** con `@MAET211` y ratificados en el **[GitHub Issue #1](https://github.com/covaleda402/ADSO-3413974/issues/1)** (`2026-12-04 00:06 COT`), reflejándolos en **(1) esta Propuesta `v1.1`**, **(2) la confirmación e invariancia del Presupuesto `B2`** (`$0 COP` de sobrecosto, manteniendo `$81.939.949 COP` Año 1 c/IVA) y **(3) el Contrato, ToR y ANS [`06-contrato-tor-ans.md`](./06-contrato-tor-ans.md)**.

---

## 1. Control de Cambios (`v1.0 → v1.1`)

| Versión | Fecha | Autor | Contraparte Validadora | Descripción del Cambio | Documento de Soporte |
| :---: | :---: | :---: | :---: |---|---|
| **`v1.0`** | `2026-12-01` | `@covaleda402` | — | Emisión inicial completa con `12` secciones, diagrama ajustado a `Variante C`, EDT de `12` tareas con ruta crítica (`60 d`), matriz de `6` riesgos (`$4,57M`) y precio Año 1 `$81.939.949 COP` (`IVA 19 %` incluido). | [`03-propuesta-tecnica-v1.0.md`](./03-propuesta-tecnica-v1.0.md) |
| **`v1.1`** | `2026-12-04` | `@covaleda402` | `@MAET211` *(Google Meet `2026-12-03` + [Issue #1](https://github.com/covaleda402/ADSO-3413974/issues/1))* | Consolidación de `SUG-01` (exactitud `B1`/`B6`/`B2`), **`AJ-01` (`SUG-02`)** (`ANS-03 S2 <= 2 h` pico + CSV semanal `3` zonas `ToR-09` sobre `bitacora_canje` y `local_comercial`), **`AJ-02` (`SUG-03`)** (ventana mantenimiento `1 h` `02:30–03:30 a. m.` + facturación mensual vencida operación `Mes 4–12`), y rechazo técnico documentado **`RECH-01` (`SUG-04`)** (`PSE/Nequi` y domicilios a Fase 2). | [`05-acta-validacion.md`](./05-acta-validacion.md), [`02-presupuesto-sw-hw.md`](./02-presupuesto-sw-hw.md) y [`06-contrato-tor-ans.md`](./06-contrato-tor-ans.md) |

---

## 2. Matriz de Propagación de Cambios (`v1.0 → v1.1`)

| ID Ajuste | Sección en Propuesta `B3` | Parámetro Modificado | Valor en `v1.0` | Valor Ajustado en `v1.1` | Impacto en Presupuesto `B2` | Impacto en Plazo / Riesgo (`EDT`) | Propagado en `B6` (`06-contrato-tor-ans.md`) |
| :---: |---|---|---|---|:---:|---|---|
| **AJ-01** *(SUG-02)* | Secciones `3.1`, `6` y `10` | Tiempo respuesta `ANS-03` (`S2` pico) + reporte CSV semanal por zonas | `<= 4 h` (`L–D 08:00–22:00`); consulta en consola sin exportación CSV semanal | **`<= 2 horas` en franja pico (`vie–dom 12:00 m.–8:00 p. m.`)** con webhook (`OP-01`) + **CSV semanal `3` zonas** | **`$0 COP`** *(cubierto dentro de bolsa `12 h/mes` en `OP-01`)* | **`0 días`** sobre ruta crítica (`usa 2 d` de `H=8 d` en `T8`) · Mitiga riesgo en hora pico fin de semana | **Parte B `ToR-09`** y **Parte C `ANS-03`** |
| **AJ-02** *(SUG-03)* | Secciones `8`, `10` y `11` | Ventana de mantenimiento programado + esquema facturación operación (`Mes 4–12`) | Mantenimiento `02:00–04:00 a. m.` (`2 h`); operación sin cláusula explícita mes vencido | **Mantenimiento `02:30–03:30 a. m.` (`1 h`)** sincronizado con S3 `03:00 a. m.` + **facturación mes vencido (`Meses 4–12`)** con hitos `30/40/30 %` en desarrollo inicial | **`$0 COP`** *(Total Año 1 intacto en **`$81.939.949 COP` c/IVA**)* | **`0 días`** · Reduce ventana nocturna de inactividad y mejora flujo de caja cliente | **Cláusula `5`** y **Parte C `ANS-01`** |
| **AJ-03** *(SUG-01)* | Secciones `4`, `6` y `8` | Saneamiento de exactitud `B1` / `B6` / `B2` | Textos `3,15/3,90/3,20` en nota `B1`, omisión de `T5` en `B6 #6`, nota implícita `G2→G3` e IVA `$1` | **`3,25 / 4,05 / 3,05`** exactos de `=SUMPRODUCT`, ruta **`T1→T2→T5→...→T12`**, nota explícita `G2→G3` (`WCAG 2.2`, `<= 5 s`) y redondeo `+$1 COP` IVA `36m` | **`$0 COP`** *(coherencia exacta confirmada con `A6` y `B2`)* | **`0 días`** · Cumple Control de Exactitud (`Rubricas_G3.md`) | **Cláusula `6`** (`B6`), [`01-analisis-comparativo-proveedores.md`](./01-analisis-comparativo-proveedores.md) y [`02-presupuesto-sw-hw.md`](./02-presupuesto-sw-hw.md) |
| **RECH-01** *(SUG-04)* | Sección `3.2` (Exclusiones) | Solicitud de pasarela bancaria (`PSE/Nequi`) y módulo domicilios sin aumentar tope | Excluido (`E1`) | **Mantenido Excluido (`E1` confirmado; ofertable únicamente como Fase 2 separada)** | `$0 COP` en `v1.1` *(evita sobrecosto `+$15M–$20M COP`)* | Evita `+30 días hábiles` (`+6 sem.`) fuera de ruta crítica `60 d` | Reforzado en **Cláusula `3`** (`Exclusiones`) |

---

## 3. Estado Consolidado de la Oferta `v1.1` (Vigente tras Validación)

- **Alcance y Arquitectura:** `6` componentes, `20` RF, `10` RNF, `10` tablas `3FN`, exportación semanal CSV por `3` zonas (`ToR-09`), diagrama ajustado [`03-diagrama-despliegue-ajustado.svg`](./03-diagrama-despliegue-ajustado.svg) (`Nodos 1, 2A, 2B, 3 y 4`). Exclusión confirmada de pasarelas `PSE/Nequi` y domicilios (`RECH-01`).
- **Cronograma (`EDT`):** `12` tareas / **`60` días hábiles**, Ruta Crítica **`T1→T2→T5→T6→T7→T9→T10→T11→T12`** (`H = 0`), absorbiendo el reporte CSV dentro de `T8` (`H = 8 d`).
- **Presupuesto Año 1 (`B2`):** Subtotal `$50.515.680` + Contingencia `$4.570.000` (`9,05 %` de `R1..R5`) + Margen `20 % s/precio` + IVA `19 %` al final = **`$81.939.949 COP`** (`25,5 %` por debajo del tope `$110M` de Variante C) y proyección `36` meses **`$133.409.473 COP`** c/IVA.
- **Facturación y ANS (`B6 v1.1`):** Hitos `30 % / 40 % / 30 %` sobre inversión inicial de desarrollo (`Meses 1–3`) + operación recurrente (`Meses 4–12`) facturada **mes vencido**; disponibilidad `>= 99,5 %` con ventana nocturna reducida a **`1 hora` (`02:30–03:30 a. m.`)**, `p95 <= 1,5 s`, `S1 <= 1 h` y **`S2 <= 2 h` en pico (`vie–dom 12:00 m.–8:00 p. m.`)**.
- **Validación formal cerrada:** Acta [`05-acta-validacion.md`](./05-acta-validacion.md) fechada el `2026-12-03` (anterior a la entrega límite del `2026-12-05 06:00 a. m. COT`) con ratificación pública por escrito de `@MAET211` en [GitHub Issue #1](https://github.com/covaleda402/ADSO-3413974/issues/1).
