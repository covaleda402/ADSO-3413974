# A6 · Estimación Preliminar de Condiciones Económicas (Variante C · 12 y 36 Meses)

**Proyecto Formativo:** Nuvora — Plataforma Transaccional Gastronómica (Caso: Centro Comercial San Pedro Plaza, Neiva)  
**Programa:** Tecnología en Análisis y Desarrollo de Software (ADSO) · Ficha `3413974`  
**Autor:** `@covaleda402`  
**Actividad:** Guía 3 · Producto 1 (`G3-P1-covaleda`) · Competencia `220501094` (RAP `593060` · Criterio `C6`)  
**Archivo Principal (Hoja de Cálculo con Fórmulas Vivas):** [`06-estimacion-condiciones-economicas.xlsx`](./06-estimacion-condiciones-economicas.xlsx) *(4 pestañas verificadas sin errores de fórmula)*  
**Variante Aplicada:** **Variante C** (Tope Año 1 `$110.000.000 COP`, TRM `$4.000 COP/USD`, IVA `19 %` al final)  
**Fecha de elaboración:** `2026-12-01` · **Versión:** `1.0`

---

## 1. Estructura del Libro de Cálculo (`06-estimacion-condiciones-economicas.xlsx`)

El archivo Excel contiene **`4` pestañas integradas con fórmulas vivas** (`=SUM`, `=SUMIFS`, `=ROUND`, `=IF`) sin valores quemados en subtotales ni totales:
1. **`1_Parametros_Resumen`:** Parámetros de Variante C (`TRM = $4.000`, `IVA = 19 %`, `Contingencia A6 = 10 %`), resúmenes dinámicos (`Software` vs `Hardware`, `Directo` vs `Indirecto`, `Único` vs `Recurrente`), banda de error (`-10 % / +20 %`) y validación automática contra el tope `$110.000.000`.
2. **`2_Costos_12_36m`:** Desglose línea a línea (`22` filas de costo: `M1..M10`, `CAP-01`, `LIC-01..04`, `HW-01..04`, `OP-01`, `IND-01..02`) con conversión USD→COP mediante fórmula y proyección Año 1, Año 2, Año 3 y Total 36 meses.
3. **`3_Talento_Modulos`:** Estimación Bottom-Up mediante el **método declarado de Horas por Módulo (`10` ítems >= `8` exigidos)** cubriendo los `20` RF, `10` RNF y `10` tablas 3FN de `G1`/`G2` (`695` horas en `3` meses).
4. **`4_Supuestos_Exclusiones`:** Listado estructurado de `8` supuestos y `5` exclusiones explícitas coherentes con `G1-P1`, `G2` y `A2`.

---

## 2. Resumen Ejecutivo de Talento Humano (Método: Horas por Módulo)

| ID | Módulo / Entregable Nuvora (`G1`/`G2`) | Rol Ejecutor | Horas | Tarifa/Hora (`COP`) | Subtotal (`COP`) | `%` |
| :---: |---|---|---:|---:|---:|---:|
| **`M1`** | Análisis final, flujos y prototipos UX/UI (`M-01..M-03`) | Analista UX/UI | `60` | `$ 40.000` | `$ 2.400.000` | `8,0 %` |
| **`M2`** | Arquitectura limpia 4 capas y esquema BD 3FN (`10` tablas) | Arquitecto Backend | `65` | `$ 50.000` | `$ 3.250.000` | `10,9 %` |
| **`M3`** | Autenticación, Seguridad `bcrypt >= 12` y `Ley 1581` | Dev Backend Senior | `65` | `$ 42.000` | `$ 2.730.000` | `9,1 %` |
| **`M4`** | Catálogo, Promociones y Caché `Redis/Valkey` (`3` zonas) | Dev Backend | `85` | `$ 42.000` | `$ 3.570.000` | `11,9 %` |
| **`M5`** | Motor de Cupones y QR Dinámico Firmado (`HMAC-SHA256`) | Dev Backend Senior | `85` | `$ 45.000` | `$ 3.825.000` | `12,8 %` |
| **`M6`** | Terminal POS Canje Atómico (`SELECT...FOR UPDATE`) y Bitácora | Dev Backend Senior | `95` | `$ 45.000` | `$ 4.275.000` | `14,3 %` |
| **`M7`** | Frontend PWA Visitante, Portal Admin y POS Web (`React 19`) | Dev Frontend React | `115` | `$ 40.000` | `$ 4.600.000` | `15,4 %` |
| **`M8`** | Cloud IaaS/DBaaS, `Nginx TLS 1.3`, Backups S3 y CI/CD | Ing. Cloud/DevOps | `55` | `$ 45.000` | `$ 2.475.000` | `8,3 %` |
| **`M9`** | Pruebas QA concurrencia (`20` req), carga (`60` conc.) y `WCAG` | Ingeniero QA | `45` | `$ 40.000` | `$ 1.800.000` | `6,0 %` |
| **`M10`** | Despliegue Producción, Simulacro `POL-DIS-02` y DNDA | Líder Técnico / Dev | `25` | `$ 40.000` | `$ 1.000.000` | `3,3 %` |
| **TOTAL** | **Construcción Integral Nuvora (`10` ítems >= `8`)** | — | **`695`** | `$ 43.058` prom. | **`$ 29.925.000`** | **`100,0 %`** |

---

## 3. Consolidación Financiera a 12 y 36 Meses (Sin IVA vs Con IVA `19 %`)

### Clasificación Cruzada (Sobre Subtotal Base sin Contingencia ni IVA)

| Dimensión | Categoría | Año 1 (`12 m`) | `% Año 1` | Total `36 Meses` | `% 36 m` |
|---|---|---:|---:|---:|---:|
| **Dominio** | **Software y Servicios** | `$ 43.435.680` | `86,0 %` | `$ 63.877.040` | `75,0 %` |
| **Dominio** | **Hardware / Infraestructura Cloud (`FT-HW-01/02`)** | `$ 7.080.000` | `14,0 %` | `$ 21.240.000` | `25,0 %` |
| **Naturaleza** | **Costos Directos** | `$ 46.105.680` | `91,3 %` | `$ 76.387.040` | `89,7 %` |
| **Naturaleza** | **Costos Indirectos** | `$ 4.410.000` | `8,7 %` | `$ 8.730.000` | `10,3 %` |
| **Periodicidad** | **Únicos (Meses 1–3)** | `$ 33.215.000` | `65,8 %` | `$ 33.215.000` | `39,0 %` |
| **Periodicidad** | **Recurrentes (`$1.441.723/mes` prom.)** | `$ 17.300.680` | `34,2 %` | `$ 51.902.040` | `61,0 %` |

### Totales, Banda de Error (`-10 % / +20 %`) y Cumplimiento de Tope Variante C

| Concepto (`Anexo D`) | Año 1 (`12 m`) | Límite Inferior (`-10 %`) | Límite Superior (`+20 %`) | Total `36 Meses` |
|---|---:|---:|---:|---:|
| **Subtotal Base (Sin IVA)** | `$ 50.515.680` | `$ 45.464.112` | `$ 60.618.816` | `$ 85.117.040` |
| **Contingencia Preliminar (`10 %` pre-matriz `B3`)** | `$ 5.051.568` | `$ 4.546.411` | `$ 6.061.882` | `$ 8.511.704` |
| **Base + Contingencia (Sin IVA)** | `$ 55.567.248` | `$ 50.010.523` | `$ 66.680.698` | `$ 93.628.744` |
| **IVA `19 %` (aplicado al final sobre Base + Contingencia)** | `$ 10.557.777` | `$ 9.501.999` | `$ 12.669.333` | `$ 17.789.461` |
| **TOTAL COSTO ESTIMADO (CON IVA)** | **`$ 66.125.025`** | **`$ 59.512.522`** | **`$ 79.350.031`** | **`$ 111.418.205`** |
| **Tope Presupuestal Año 1 (Variante C)** | `$ 110.000.000` | `$ 110.000.000` | `$ 110.000.000` | `N/A (Tope = Año 1)` |
| **Holgura Disponible vs Tope Año 1** | **`$ 43.874.975`** *(CUMPLE)* | `$ 50.487.478` | **`$ 30.649.969`** *(CUMPLE)* | — |

> **Nota de transición hacia Producto 2 (`B2`/`B3`):** En esta fase de especificaciones técnicas (`P1`), se aplica una reserva preliminar paramétrica del `10 %` (`$5.051.568`) con banda `-10 % / +20 %`. En el Presupuesto definitivo (`B2`) del Producto 2, el subtotal base se mantiene intacto (`$50.515.680`), la contingencia se reemplaza exactamente por la suma de los **Valores Esperados** de los riesgos cubiertos de la matriz `B3`, y se añade el margen comercial para obtener el precio de venta final al cliente respetando holgadamente el tope de `$110.000.000 COP`.
