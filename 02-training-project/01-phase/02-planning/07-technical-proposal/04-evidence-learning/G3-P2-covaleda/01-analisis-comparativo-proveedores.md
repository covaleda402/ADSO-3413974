# B1 · Análisis Comparativo de Proveedores y TCO a 36 Meses (Variante C)

**Proyecto Formativo:** Nuvora — Plataforma Transaccional Gastronómica (Caso: Centro Comercial San Pedro Plaza, Neiva)  
**Programa:** Tecnología en Análisis y Desarrollo de Software (ADSO) · Ficha `3413974`  
**Autor:** `@covaleda402`  
**Actividad:** Guía 3 · Producto 2 (`G3-P2-covaleda`) · Competencia `220501094` (RAP `593062` · Criterio `C1`)  
**Libro de Cálculo con Fórmulas Vivas:** [`01-analisis-comparativo-proveedores.xlsx`](./01-analisis-comparativo-proveedores.xlsx) *(3 pestañas verificadas con `0` errores)*  
**Variante Aplicada:** **Variante C** (`250` usuarios, `60` concurrentes, `3` zonas, `99,5 %` mensual, TRM `$4.000 COP/USD`)  
**Fecha de consulta de fuentes y elaboración:** `2026-12-01` *(revisado y sincronizado `2026-12-02`)*

---

## 1. Criterios de Evaluación Ponderados (Total = `100 %`)

Todas las alternativas se normalizaron estrictamente contra las **mismas especificaciones y cantidades** de las fichas técnicas de infraestructura del Producto 1 ([`FT-HW-01` y `FT-HW-02`](../G3-P1-covaleda/02-fichas-tecnicas-diligenciadas.md)).

| ID | Criterio Objetivo (`C1`) | Peso | Regla de Calificación (`1` a `5`) |
| :---: |---|---:|---|
| **CR1** | Costo Total de Propiedad (`TCO` 36 meses en `COP`, sin cargos ocultos) | `30 %` | `5` = Menor TCO predecible; `1` = Mayor TCO o sobrecostos variables |
| **CR2** | Ajuste técnico estricto a ficha `P1` (`vCPU`, `RAM`, `NVMe`, `VPC`, `S3`) | `25 %` | `5` = Cumple sin sobreespecificar ni subdimensionar; `1` = Desajuste crítico |
| **CR3** | Disponibilidad SLA (`>= 99,9 %` IaaS) y latencia hacia Neiva (`<= 90 ms`) | `20 %` | `5` = `>= 99,99 %` / costa Este o Miami; `1` = Región lejana o sin respaldo SLA |
| **CR4** | Respaldos automatizados y facilidad contractual `Decreto 1074/2015` (`DPA`) | `15 %` | `5` = Backups integrados + DPA público + cohesión proveedor; `1` = Disperso |
| **CR5** | Simplicidad operativa DevOps e interoperabilidad sin atadura propietaria | `10 %` | `5` = Panel unificado, S3/Postgres estándar, sin egress sorpresa; `1` = Complejidad IAM |
| **TOTAL** | **Sumatoria Verificada (`=SUM` en Excel)** | **`100 %`** | — |

---

## 2. Categoría 1 · Servidores Virtuales Cloud (`FT-HW-01`: Prod + Staging)

**Requisito normalizado `FT-HW-01`:** `1` VPS Producción (`>= 4 vCPU`, `>= 8 GB RAM`, `>= 160 GB SSD/NVMe`, `>= 4 TB`, backup semanal) + `1` VPS Staging (`>= 2 vCPU`, `>= 4 GB RAM`, `>= 80 GB`, `POL-DIS-02`) + SLA `>= 99,9 %`.

| Alternativa Real | Plan Normalizado Exacto | Costo Mes (`USD`) | Costo Mes (`COP`) | Año 1 (`COP`) | Puntaje Ponderado | Decisión |
|---|---|---:|---:|---:|---:| :---: |
| **1. DigitalOcean Droplets** (`NYC`) | Basic `4 vCPU / 8 GB / 160 GB` (`$48`) + Backup `20 %` (`$9,60`) + Staging `2 vCPU / 4 GB / 80 GB` (`$24`) | `$81,60` | `$ 326.400` | `$ 3.916.800` | **`5,00`** | **RECOMENDADA** |
| **2. Vultr High Performance AMD** (`Miami`) | High Perf AMD `4 vCPU / 8 GB / 180 GB NVMe` (`$48`) + Backup `20 %` (`$9,60`) + Staging `2 vCPU / 4 GB / 80 GB` (`$24`) | `$81,60` | `$ 326.400` | `$ 3.916.800` | `4,75` | **Mejor Descartada** |
| **3. AWS Lightsail** (`Virginia`) | Plan mínimo con `4 vCPU` obliga `16 GB / 320 GB` (`$84`) + Snapshots (`~$8`) + Staging `4 GB / 2 vCPU / 80 GB` (`$24`) | `$116,00` | `$ 464.000` | `$ 5.568.000` | `3,25` | **Descartada** |

### TCO Completo a 36 Meses · Categoría 1 (Recomendada vs Mejor Descartada)
*(Incluye los 5 componentes de TCO: implementación, infraestructura 36m, licencias, soporte 36m y capacitación)*:

| Componente del `TCO` (`36` meses, sin IVA) | DigitalOcean (Recomendada) | Vultr HP AMD (Mejor Descartada) | Nota Justificativa |
|---|---:|---:|---|
| 1. Implementación / Aprovisionamiento inicial (`M8`) | `$ 2.475.000` | `$ 2.655.000` | Vultr requiere `+4 h` (`+$180.000`) de puente VPN/túnel al operar fuera de VPC DO. |
| 2. Suscripción IaaS `36` meses (`Prod + Staging + Backups`) | `$ 11.750.400` | `$ 11.750.400` | Tarifa idéntica `$326.400/mes × 36 meses`. |
| 3. Licencias OS/Contenedores/Proxy (`Ubuntu/Docker/Nginx`) | `$ 0` | `$ 0` | Software libre permisivo / Apache-2.0 (`A4`). |
| 4. Soporte técnico atribuible (`50 %` de `12 h/m × 36 m`) | `$ 9.720.000` | `$ 9.720.000` | `6 h/mes × $45.000 × 36 meses` de operación y monitoreo. |
| 5. Capacitación operativa inicial (`50 %` módulo `CAP-01`) | `$ 400.000` | `$ 400.000` | Transferencia de operación y runbooks `POL-DIS-02`. |
| **TOTAL TCO 36 MESES (`Cat. 1`)** | **`$ 24.345.400`** | **`$ 24.525.400`** | **Ahorro neto DO: `$ 180.000 COP`** + unificación de VPC/DPA. |

- **Por qué se descartan Vultr y AWS Lightsail:** En **AWS Lightsail**, el paquete de `8 GB RAM` solo entrega **`2 vCPU`** (`$44 USD/mes`), incumpliendo `FT-HW-01` (`>= 4 vCPU`); escalar al paquete de `4 vCPU` obliga a pagar `16 GB RAM` (`$84/mes`), elevando el costo IaaS un `+42 %`. En **Vultr**, la línea *High Frequency* de `$48` solo incluye **`3 vCPU / 8 GB / 256 GB NVMe`** (insuficiente en cómputo frente a `>= 4 vCPU`), por lo cual se normaliza con **High Performance AMD (`4 vCPU / 8 GB / 180 GB NVMe`, `$48`)**; empata en tarifa IaaS mensual, pero al evaluarse junto con la Categoría 2 resulta mucho más costosa en DB+Storage (`$108` vs `$65,90`) y obligaría arquitectura multi-nube.

---

## 3. Categoría 2 · Base de Datos PostgreSQL VPC y Respaldos S3 (`FT-HW-02`)

**Requisito normalizado `FT-HW-02`:** `1` Base de Datos administrada PostgreSQL `15+` en red privada VPC (`>= 2 vCPU / 4 GB RAM / >= 60 GB NVMe`) + `1` Bucket S3 (`>= 250 GB`, backups diarios `30` días).

| Alternativa Real | Servicio Normalizado Exacto | Costo Mes (`USD`) | Costo Mes (`COP`) | Año 1 (`COP`) | Puntaje Ponderado | Decisión |
|---|---|---:|---:|---:|---:| :---: |
| **1. DigitalOcean Managed DB + Spaces** (`NYC`) | Managed PostgreSQL `2 vCPU / 4 GB / 60 GiB` (`$60,90`) + Spaces `250 GiB` c/1 TB transf. (`$5,00`) | `$65,90` | `$ 263.600` | `$ 3.163.200` | **`5,00`** | **RECOMENDADA** |
| **2. AWS RDS Postgres + S3 Standard** (`Virginia`) | RDS `db.t4g.medium` Single-AZ (`$47,45`) + `100 GB gp3` (`$11,50`) + S3 `250 GB` (`$5,75`) | `$64,70` *(base)* | `$ 258.800` | `$ 3.105.600` | `4,05` | **Mejor Descartada** |
| **3. Vultr Managed DB + Object Storage** (`Miami`) | Managed PostgreSQL `2 vCPU / 4 GB` (`$90,00`) + Object Storage `1 TB` (`$18,00`) | `$108,00` | `$ 432.000` | `$ 5.184.000` | `3,05` | **Descartada** |

### TCO Completo a 36 Meses · Categoría 2 (Recomendada vs Mejor Descartada)

| Componente del `TCO` (`36` meses, sin IVA) | DO Managed+Spaces (Rec.) | AWS RDS+S3 (Mejor Desc.) | Nota Justificativa |
|---|---:|---:|---|
| 1. Integración inicial VPC / Seguridad IAM / VPN cross-cloud | `$ 0` | `$ 540.000` | RDS fuera de VPC DO requiere `+12 h` (`$540k`) de túnel VPN/TLS y políticas IAM. |
| 2. Suscripción DBaaS + Storage base `36` meses | `$ 9.489.600` | `$ 9.316.800` | Tarifa fija `DO $65,90/m` vs `AWS $64,70/m` base (sin créditos CPU extra). |
| 3. Tráfico saliente S3 / cross-cloud estimado (`~40 GB/m × $0,09`) | `$ 0` | `$ 518.400` | DO incluye `1 TB/mes` sin costo en Spaces; AWS factura `$0,09/GB` de salida externa. |
| 4. Licencia motor `PostgreSQL 15+` (`PostgreSQL License`) | `$ 0` | `$ 0` | Licencia permisiva sin regalías (`A4`). |
| 5. Soporte DBA, parches y simulacros (`50 %` de `12 h/m + cap.`) | `$ 10.120.000` | `$ 10.120.000` | `6 h/mes × $45k × 36 m` (`$9.720k`) + `$400k` capacitación restauración S3. |
| **TOTAL TCO 36 MESES (`Cat. 2`)** | **`$ 19.609.600`** | **`$ 20.495.200`** | **Ahorro neto DO: `$ 885.600 COP`** + latencia `< 1 ms` dentro de la misma VPC. |

- **Por qué se descartan AWS RDS+S3 y Vultr Managed DB:** En AWS RDS se aprovisiona `100 GB gp3` para asegurar margen operativo de IOPS base (`3.000`), WAL y snapshots frente a `60 GiB` base de DO (`nota: incluso bajando a 60 GB gp3, el ahorro neto de -$4,60/m = -$662k en 36 m seguiría superado por costos de VPN cross-cloud, egresos y créditos burstable`). Además, la instancia `t4g` cobra **`$0,075/vCPU-h`** al exceder su línea base de CPU en horas pico, factura egreso externo (`$0,09/GB`) y agrega `+15–25 ms` de latencia cross-cloud si los VPS de aplicación corren en DigitalOcean, dejando un **TCO 36 meses `$885.600 COP` más alto** que DigitalOcean unificado. **Vultr Managed DB** asciende a `$108 USD/mes` (`+64 %` más costosa en nube).

---

## 4. Decisión Unificada de Proveedor Cloud y Fuentes Consultadas

- **Arquitectura Recomendada (`FT-HW-01 + FT-HW-02`):** **DigitalOcean (Región `NYC`)** integrado: **`USD $147,50 / mes` = `$590.000 COP / mes`** (**`$7.080.000 COP / año 1`** · **`$21.240.000 COP / 36 meses`**), generando un ahorro conjunto de **`$1.065.600 COP` en TCO a 36 meses** frente a las mejores alternativas descartadas y simplificando a **1 único Contrato de Transmisión Internacional (`Decreto 1074/2015`)**. Esta cifra coincide exactamente peso a peso con [`A6`](../G3-P1-covaleda/06-estimacion-condiciones-economicas.xlsx) y el Presupuesto [`B2`](./02-presupuesto-sw-hw.xlsx).

| Proveedor | URL Pública Verificada | Fecha de Consulta | Conceptos Verificados |
|---|---|---|---|
| **DigitalOcean Pricing** | `https://www.digitalocean.com/pricing` | `2026-12-01` | Droplets (`$48`, `$24`, `+20 %` backup), Managed Postgres (`$60,90`), Spaces (`$5,00`) |
| **Vultr Pricing** | `https://www.vultr.com/pricing/` | `2026-12-01` | High Perf AMD `4vCPU/8GB/180GB` (`$48`, vs High Freq `$48` = `3vCPU`), Managed PG (`$90`), Obj (`$18`) |
| **AWS Lightsail** | `https://aws.amazon.com/lightsail/pricing/` | `2026-12-01` | Bundles `8 GB / 2 vCPU` (`$44`) y `16 GB / 4 vCPU` (`$84`), `4 GB / 2 vCPU` (`$24`) |
| **AWS RDS & Amazon S3** | `https://aws.amazon.com/rds/postgresql/pricing/` y `https://aws.amazon.com/s3/pricing/` | `2026-12-01` | RDS `db.t4g.medium us-east-1` (`$0,065/h = $47,45/m`), `gp3` (`$0,115/GB-m`), S3 (`$0,023/GB-m`) |
