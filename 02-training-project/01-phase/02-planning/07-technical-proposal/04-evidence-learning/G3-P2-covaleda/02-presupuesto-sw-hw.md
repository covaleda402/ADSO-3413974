# B2 · Presupuesto de Software y Hardware con Trazabilidad Arquitectónica (Variante C)

**Proyecto Formativo:** Nuvora — Plataforma Transaccional Gastronómica (Caso: Centro Comercial San Pedro Plaza, Neiva)  
**Programa:** Tecnología en Análisis y Desarrollo de Software (ADSO) · Ficha `3413974`  
**Autor:** `@covaleda402`  
**Actividad:** Guía 3 · Producto 2 (`G3-P2-covaleda`) · Competencia `220501094` (RAP `593062` · Criterio `C2`)  
**Archivo Principal (Hoja de Cálculo con Fórmulas Vivas):** [`02-presupuesto-sw-hw.xlsx`](./02-presupuesto-sw-hw.xlsx) *(4 pestañas verificadas sin errores)*  
**Variante Aplicada:** **Variante C** (`250` usuarios, `60` concurrentes, `3` zonas, `99,5 %` mensual, Tope Año 1 `$110.000.000 COP`, TRM `$4.000 COP/USD`, IVA `19 %` al final)  
**Fecha de elaboración:** `2026-12-01` *(revisión `.xlsx` `2026-12-02` · validación `v1.1` `2026-12-03`)* · **Versión:** `1.1` *(Invariancia numérica post-validación `B5`)*

---

## 1. Coherencia Total (`A6 ↔ B1 ↔ B2 ↔ Diagrama B3`)

- **Coherencia con `A6` (Producto 1):** Mantiene exactamente el **Subtotal Costo Base = `$50.515.680 COP` (`Año 1`)** y **`$85.117.040 COP` (`36 meses`)**, refinando únicamente la reserva de contingencia preliminar (`10 %` en P1) por la **suma exacta de Valores Esperados** de los `5` riesgos cubiertos en la matriz `B3` (`$4.570.000 COP = 9,05 %`), más el **Margen Comercial declarado sobre el precio de venta (`20 %`)** y el **IVA `19 %` aplicado al final** (`Anexo D`).
- **Coherencia con `B1` (Proveedores):** Adopta la arquitectura unificada recomendada en **DigitalOcean NYC** (`FT-HW-01`: `$326.400/mes` + `FT-HW-02`: `$263.600/mes` = **`$590.000 COP/mes` = `$7.080.000 COP/año`**).
- **Trazabilidad 1:1 al Diagrama de Despliegue (`B3`):** Cada una de las `23` filas del presupuesto en la hoja `2_Detalle_SW_HW_Trazab` está ligada explícitamente a su nodo/componente de [`03-diagrama-despliegue-ajustado.svg`](./03-diagrama-despliegue-ajustado.svg), incluyendo la exclusión justificada del **`Nodo 1`** (dispositivos finales existentes de visitantes/cajeros, `$0` CAPEX cliente).

---

## 2. Resumen Ejecutivo por `7` Categorías y Separación `SW` / `HW`

| # | Categoría Presupuestal (`>= 6`) | Año 1 (`Sin IVA`) | `% Subt.` | Total `36 Meses` (`Sin IVA`) | Dominio Principal | Nodos Diagrama `B3` Asociados |
| :---: |---|---:|---:|---:| :---: |---|
| **1** | **Talento Humano (`M1..M10`)** | `$ 29.925.000` | `59,24 %` | `$ 29.925.000` | Software | Nodos `1`, `2A`, `2B`, `3` y `4` |
| **2** | **Licencias de Software y SaaS (`LIC-01..04`)** | `$ 1.820.680` | `3,60 %` | `$ 4.982.040` | Software | `Nodo 4` (Figma, GitHub, Resend, DNS) + `Nodo 2A` (`TLS`) |
| **3** | **Hardware / Infraestructura Cloud Base (`HW-01/02`)** | `$ 3.916.800` | `7,75 %` | `$ 11.750.400` | **Hardware** | `Nodo 2A` (VPS Prod) + `Nodo 2B` (VPS Staging) |
| **4** | **Nube DBaaS VPC, S3 y Operación (`HW-03/04` + `OP-01`)** | `$ 9.643.200` | `19,09 %` | `$ 28.929.600` | **Hardware** (`$3,16M`) + SW (`$6,48M`) | `Nodo 3` (`HW-03/04`: PostgreSQL VPC + S3) + Operación `2A/2B/3` (`OP-01`, separados por Dominio abajo) |
| **5** | **Capacitación y Soporte Inicial (`CAP-01` + Garantía 90d)** | `$ 800.000` | `1,58 %` | `$ 800.000` | Software | `Nodo 1` (Locatarios/Cajeros `3` zonas) + `2A` |
| **6** | **Gastos Indirectos (`IND-01/02`)** | `$ 4.410.000` | `8,73 %` | `$ 8.730.000` | Software | Transversal proyecto (`3 m`) y operación (`36 m`) |
| — | **SUBTOTAL COSTO BASE PROYECTO (`A1` / `36 m`)** | **`$ 50.515.680`** | **`100,0 %`** | **`$ 85.117.040`** | — | **SW Año 1:** `$43.435.680` (`86,0 %`) · **HW Año 1:** `$7.080.000` (`14,0 %`) |
| **7** | **Contingencia (`R1..R5` Valores Esperados `B3`)** | **`$ 4.570.000`** | **`9,05 %`** | **`$ 4.570.000`** | Reserva Riesgos | Cubre `R1..R5` dentro de `5 %–15 %` (`R6` sin caja) |

### Separación por Naturaleza y Periodicidad (Sobre Subtotal Base)

| Clasificación | Segmento | Año 1 (`Sin IVA`) | `% Año 1` | `36 Meses` (`Sin IVA`) |
|---|---|---:|---:|---:|
| **Dominio** | **Software y Servicios** | `$ 43.435.680` | `86,0 %` | `$ 63.877.040` |
| **Dominio** | **Hardware / Infraestructura Cloud** | `$ 7.080.000` | `14,0 %` | `$ 21.240.000` |
| **Naturaleza** | **Costos Directos** | `$ 46.105.680` | `91,3 %` | `$ 76.387.040` |
| **Naturaleza** | **Costos Indirectos** | `$ 4.410.000` | `8,7 %` | `$ 8.730.000` |
| **Periodicidad** | **Costos Únicos (Meses 1–3)** | `$ 33.215.000` | `65,8 %` | `$ 33.215.000` |
| **Periodicidad** | **Costos Recurrentes (`$1.441.723/mes` prom.)** | `$ 17.300.680` | `34,2 %` | `$ 51.902.040` |

---

## 3. Cálculo de Contingencia, Margen Declarado, Precio de Venta e IVA `19 %`

1. **Método de Margen Declarado (`Anexo D`):** Se utiliza **Margen Bruto sobre el Precio de Venta (`20,0 %`)**, calculado mediante la fórmula **`Precio_Venta_sin_IVA = Costo_Total_c_Contingencia / (1 - 0,20)`**. *(No corresponde a recargo del 20 % sobre costo; un margen de 20 % sobre precio equivale exactamente a un recargo de 25 % sobre el costo).*
2. **Aplicación del IVA (`Anexo D`):** El **`19 %`** de IVA se aplica al final sobre el total con contingencia y precio gravable ofertado al contratante.

| Concepto Financiero Final | Fórmula Aplicada (`02-presupuesto-sw-hw.xlsx`) | Año 1 (`12 m`) | Total `36 Meses` |
|---|---|---:|---:|
| **Subtotal Costos Base (`SW + HW`)** | `=SUM(Año 1)` | `$ 50.515.680` | `$ 85.117.040` |
| **Reserva de Contingencia (`R1..R5` de `B3`)** | `=SUMIFS(VE riesgos cubiertos = Sí)` (`9,05 %`) | `$ 4.570.000` | `$ 4.570.000` |
| **Costo Base Total + Contingencia (Sin IVA)** | `Subtotal + Contingencia` | **`$ 55.085.680`** | **`$ 89.687.040`** |
| **Utilidad Comercial Bruta (`20 % s/Precio`)** | `Precio Venta sin IVA − Costo Total` | `$ 13.771.420` | `$ 22.421.760` |
| **Precio de Venta Ofertado Antes de IVA** | `Costo / (1 - 0,20)` | **`$ 68.857.100`** | **`$ 112.108.800`** |
| **IVA `19 %` (Al final sobre valor gravable)** | `Precio Venta sin IVA × 19 %` | `$ 13.082.849` | `$ 21.300.673` |
| **PRECIO TOTAL AL CLIENTE (IVA 19 % INCLUIDO)** | `Base Gravable + IVA 19 %` | **`$ 81.939.949`** | **`$ 133.409.473`** |
| **Validación vs Tope Año 1 Variante C (`$110.000.000`)** | `Tope − Precio Año 1 c/IVA` | **`CUMPLE (Holgura: $ 28.060.051 / 25,5 % debajo)`** | — |

> **Notas contables de exactitud:**  
> - **Redondeo IVA a `36` meses (`+$1 COP`):** En la hoja `2_Detalle_SW_HW_Trazab`, los IVA de Año 2 y Año 3 (`$21.625.850 × 19 % = $4.108.911,50`) se redondean al peso en cada vigencia (`$4.108.912/año`), sumando `$21.300.673` frente a `$21.300.672` de aplicar `19 %` directo sobre el acumulado `36m` (`$112.108.800`).  
> - **Separación Software / Hardware en Categoría 4:** Aunque la Categoría `4` agrupa Nube DBaaS/Storage (`HW-03/04`) y Operación (`OP-01`) conforme a la estructura sugerida, la Sección 3 del libro Excel los separa estrictamente vía `=SUMIFS` en **Hardware** (`$3.163.200/año`) y **Software** (`$6.480.000/año`), totalizando exactos `$7.080.000 HW` + `$43.435.680 SW` = `$50.515.680` en Año 1.

---

## 4. Trazabilidad del Flujo de Caja a `36` Meses

La pestaña **`4_Flujo_36_Meses`** proyecta mes a mes (`Mes 1` a `Mes 36`) el egreso interno de costos + contingencia distribuido acorde con los hitos contractuales de `B6` (`30 %` Mes 1, `40 %` Mes 2, `30 %` Mes 3 para construcción inicial) y operación mensual continua (`$1.438.000/mes` + renovación dominio `.com` `$44.680` en Mes 1, Mes 13 y Mes 25), cerrando en **`$55.085.680` al Mes 12** y **`$89.687.040` al Mes 36** (`100 %` coincidente con `Subtotal + Contingencia`).

---

## 5. Control de Cambios y Reflejo de Validación `v1.1` (`B5` / `B7`)

| Versión | Fecha | Ajuste Validado (`B5` / `B7`) | Efecto en Cifras del Libro `02-presupuesto-sw-hw.xlsx` | Impacto en Tope (`$110M`) |
| :---: | :---: |---|---|---|---:|
| **`v1.0`** | `2026-12-01` | Emisión base con `7` categorías, reserva `R1..R5` (`$4.570.000`), margen `20 % s/precio` e IVA `19 %` al final. | Total Año 1 = **`$81.939.949 COP` c/IVA** · Total `36m` = **`$133.409.473 COP` c/IVA**. | `$28.060.051` debajo |
| **`v1.1`** | `2026-12-03` | **`AJ-01` (`ToR-09` CSV + `ANS-03 S2 <= 2 h` pico):** absorbido dentro de `T8` (`H=8 d`) y `OP-01` (`12 h/m`).<br>**`AJ-02` (`ANS-01` ventana `1 h` + mes vencido `OP-01` `Mes 4–12`):** mantiene `30/40/30 %` en desarrollo inicial.<br>**`AJ-03` (`SUG-01`):** nota de redondeo `+$1 COP` IVA `36m`.<br>**`RECH-01` (`SUG-04`):** pasarela `PSE/Nequi` y domicilios rechazados para Fase 1 (evita `+$15M–$20M`). | **`$0 COP` de variación neta** *(se confirma **100 % la invariancia numérica** del libro `.xlsx` en `$81.939.949 COP` Año 1 c/IVA y `$133.409.473 COP` a `36m`)*. | **`$0`** (`$28.060.051` debajo) |
