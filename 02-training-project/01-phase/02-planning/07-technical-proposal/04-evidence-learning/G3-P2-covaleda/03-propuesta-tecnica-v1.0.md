# B3 · Propuesta Técnica y Comercial Nuvora — Versión `1.0` (`Variante C`)

**Proyecto:** Nuvora — Plataforma Transaccional Gastronómica (Plazoleta de Comidas, C.C. San Pedro Plaza, Neiva)  
**Autor / Proponente:** `@covaleda402` · Tecnología en Análisis y Desarrollo de Software (ADSO) · Ficha `3413974`  
**Actividad:** Guía 3 · Producto 2 (`G3-P2-covaleda`) · Competencia `220501094` (RAP `593062` · Criterio `C3`)  
**Versión:** `v1.0` (Base de Negociación) · **Fecha de emisión:** `2026-12-01` · **Vigencia de la oferta:** `30` días calendario (`hasta 2026-12-31`)  
**Escenario Aplicado:** **Variante C** (`250` usuarios totales, `60` concurrentes pico, `3` zonas operativas, `99,5 %` disponibilidad mensual, Tope Año 1 `$110.000.000 COP`, TRM `$4.000 COP/USD`)

---

## 1. Resumen Ejecutivo

El presente documento formaliza la propuesta técnica y económica (**versión `1.0`**) para el diseño, construcción, aseguramiento, despliegue y operación inicial de **Nuvora**, una plataforma web progresiva (**PWA**) y terminal web de punto de venta (**POS**) orientada a dinamizar el consumo presencial de las **`3` zonas de la plazoleta de comidas** del Centro Comercial San Pedro Plaza (Neiva, Huila).

A partir de los artefactos de análisis y arquitectura elaborados en Guía 1 y Guía 2 (`20` requisitos funcionales, `10` RNF, arquitectura limpia de `4` capas y modelo `3FN` de `10` tablas) y de las especificaciones del Producto 1 (`A1`–`A6`), se presenta una solución dimensionada exactamente para la **Variante C (`250` usuarios registrados, `60` concurrentes en franja pico, `99,5 %` de disponibilidad mensual)** bajo infraestructura unificada en **DigitalOcean (`NYC`)**, seleccionada por su mejor **TCO a 36 meses** en [`01-analisis-comparativo-proveedores.xlsx`](./01-analisis-comparativo-proveedores.xlsx).

| Indicador Clave de la Oferta (`v1.0`) | Valor Declarado (`Variante C`) | Referente |
|---|---|---|
| **Plazo de construcción e implantación** | **`12` semanas (`60` días hábiles)** en `3` hitos (`30 % / 40 % / 30 %`) | Sección `6` (`EDT` / `CPM`) |
| **Costo interno base + Contingencia Año 1 (`sin IVA`)** | `$50.515.680 + $4.570.000 (9,05 %)` = **`$55.085.680 COP`** | [`02-presupuesto-sw-hw.xlsx`](./02-presupuesto-sw-hw.xlsx) |
| **Precio de Venta Ofertado Año 1 (`Antes de IVA`)** | **`$68.857.100 COP`** *(incluye margen comercial `20 %` sobre precio)* | Sección `8` y `Anexo D` |
| **Precio Total al Cliente Año 1 (`IVA 19 % incluido`)** | **`$81.939.949 COP`** *(ahorro `$28.060.051` = `25,5 %` bajo tope `$110M`)* | Tope `Anexo A` (`CUMPLE`) |
| **Disponibilidad garantizada (`ANS-01`)** | **`>= 99,5 %` mensual** (`<= 216 min` / `3,6 h` máx. caída mes), latencia `p95 <= 1,5 s` | [`06-contrato-tor-ans.md`](./06-contrato-tor-ans.md) |

---

## 2. Entendimiento de la Necesidad del Negocio

La plazoleta de comidas del C.C. San Pedro Plaza reúne decenas de comercios gastronómicos distribuidos en `3` zonas de alta afluencia en almuerzos y fines de semana. Hoy, la gestión de promociones y fidelización enfrenta tres cuellos de botella críticos documentados en [`G1-P1`](../../../../01-analysis/03-conceptual-model/04-evidence-learning/G1-P1-covaleda/01-caracterizacion-y-metodologia.md):
1. **Desconexión promocional sin medición real:** Volantes impresos o redes sociales genéricas no permiten saber cuántos visitantes acuden al local ni redimen efectivamente una oferta por franja horaria.
2. **Riesgo de fraude por doble redención en caja:** Sin validación atómica centralizada en servidor, un cliente puede presentar capturas de pantalla repetidas en cajas simultáneas de un comercio o usar un mismo cupón fuera de ventana horaria (`RN-01`–`RN-05`).
3. **Resistencia operativa ante hardware costoso:** Los locatarios requieren validar cupones desde tabletas, portátiles o celulares de mostrador ya existentes, con tiempos menores a `1,5 s` en hora pico y respaldo alfanumérico (`8` caracteres) cuando falle la cámara óptica.

**Nuvora** resuelve estas necesidades mediante cupones QR dinámicos con vigencia de `120 minutos`, bloqueo transaccional pesimista (`SELECT ... FOR UPDATE`), auditoría criptográfica inmutable y analítica básica por local, sin imponer compras de equipos POS ni comisiones de pasarelas de pago externas.

---

## 3. Alcance del Proyecto (Inclusiones, Exclusiones y Supuestos)

### 3.1 Inclusiones dentro del Alcance Contractual
- **Plataforma Software Nuvora (`FT-SW-01`):** Desarrollo integral e implantación de los **`6` componentes arquitectónicos** (`Autenticación`, `Catálogo`, `Promociones`, `Cupones`, `POS Canje`, `Auditoría`), cubriendo **`20` RF**, **`10` RNF** y **`10` tablas normalizadas en `3FN` (`64` columnas)** en PostgreSQL `15+`.
- **Tres interfaces operativas adaptativas:** PWA Visitante móvil (`360–430 px`), Consola de Locatario/Administrador (`3` zonas operativas) y Terminal POS Web (`1024×768+` y tablet) cumpliendo **W3C WCAG 2.2 AA (`>= 90` en Lighthouse)**.
- **Servicios e Infraestructura Año 1 (`FT-SW-02`, `FT-HW-01`, `FT-HW-02`):** Aprovisionamiento en DigitalOcean NYC (`VPS Prod 4vCPU/8GB` + `VPS Staging 2vCPU/4GB` + `Managed PostgreSQL VPC 2vCPU/4GB` + `Spaces S3 250 GiB`), correo transaccional `Resend Pro`, dominio `.com`, certificado `TLS 1.3`, capacitación (`20 h` en `3` zonas), operación (`12 h/mes`) y garantía de `90` días.

### 3.2 Exclusiones Explícitas
1. **E1 — Pasarelas de pago en línea y logística de domicilios:** Excluidos expresamente del alcance desde `G1-P1`/`G2`; el pago de alimentos y redención de descuentos ocurren presencialmente en la caja del local.
2. **E2 — Adquisición de hardware cliente (`Nodo 1`):** No incluye compra de teléfonos para visitantes ni computadores, tabletas o lectores de código de barras físicos en las cajas de los restaurantes (`$0` CAPEX en hardware cliente).
3. **E3 — Tasas oficiales ante la SIC o asesoría jurídica externa:** El equipo entrega el paquete técnico listo para el registro declarativo de soporte lógico ante la **DNDA**; eventuales trámites marcarios ante la SIC son facultativos y a cargo del contratante.
4. **E4 — Soporte presencial 24/7 en sitio:** La operación incluye `12 h/mes` de soporte remoto, monitoreo y simulacro mensual `POL-DIS-02` con horario prioritario de `8:00 a. m. a 10:00 p. m.` (`RNF-06`).
5. **E5 — Fotografía gastronómica y carga masiva de menús:** Cada local autogestiona sus fotos y textos promocionales desde la consola web tras la capacitación inicial (`CAP-01`).

### 3.3 Supuestos Metodológicos y Financieros
- **Variante C (`Anexo A`):** `250` usuarios registrados (`75` cuentas operativas en `3` zonas + `175` visitantes piloto), `60` usuarios concurrentes pico, disponibilidad **`>= 99,5 %` mensual**, tope Año 1 **`$110.000.000 COP`**.
- **Reglas Monetarias (`Anexo D`):** Cifras en pesos colombianos (`COP`), TRM de referencia **`$4.000 COP/USD`**, IVA del **`19 %`** aplicado al final sobre base gravable con contingencia, y margen comercial declarado del **`20 %` sobre el precio de venta (`Costo / (1 - 0,20)`)**.
- **Cumplimiento Comercial Limpio (`A4`):** Toda herramienta y dependencia (`12` paquetes `MIT/Apache-2.0`, `Valkey/Redis <= 7.2.4 BSD-3`, `Figma Pro`, `GitHub Team`, `Resend Pro`) cuenta con licenciamiento comercial vigente sin planos educativos.

---

## 4. Solución Técnica Propuesta y Arquitectura de Despliegue Ajustada

### 4.1 Patrones Arquitectónicos y Degradación Limpia
La solución conserva intacta la arquitectura limpia de `4` capas de [`G2-P1/04`](../../../06-architecture/04-evidence-learning/G2-P1-covaleda/04-arquitectura-decisiones-rnf.md) aplicando Inversión de Dependencias (`Presentación → Aplicación → Dominio ← Infraestructura`), el patrón **`Strategy`** (`IEstrategiaDescuento`: porcentaje, monto fijo, 2x1/combo) y el patrón **`Facade`** (`CanjeCuponFacade`) que orquesta atómicamente la firma `HMAC-SHA256`, la transacción SQL con `SELECT ... FOR UPDATE` y la escritura *append-only* en `bitacora_canje` con hash `SHA-256`.

### 4.2 Diagrama de Despliegue Ajustado a Variante C (`G2-P1/06 → B3`)
Respecto al diagrama original de [`G2-P1/06-vista-despliegue.md`](../../../06-architecture/04-evidence-learning/G2-P1-covaleda/06-vista-despliegue.md), este diagrama ajustado incorpora: **(i)** segmentación explícita del **`Nodo 1` en `3` zonas** excluyendo CAPEX de cliente (`E2`); **(ii)** reemplazo/fijación de imagen **`Valkey / Redis <= 7.2.4 (BSD-3)`** resolviendo la alerta de licencia de `A4`; **(iii)** incorporación física del **`Nodo 2B` (VPS Staging QA)** para pruebas de `60` concurrentes y simulacro mensual `POL-DIS-02`; y **(iv)** nodo de servicios **`Nodo 4` (`FT-SW-02` + CI/CD)** con mapeo 1:1 hacia el presupuesto [`B2`](./02-presupuesto-sw-hw.xlsx):

![Diagrama de Despliegue Ajustado Variante C](./03-diagrama-despliegue-ajustado.svg)

*Fuentes del diagrama editable y vectorial:* [`03-diagrama-despliegue-ajustado.drawio`](./03-diagrama-despliegue-ajustado.drawio) · [`03-diagrama-despliegue-ajustado.svg`](./03-diagrama-despliegue-ajustado.svg).

| Nodo en el Diagrama (`B3`) | Componentes y Protocolos / Puertos | Vínculo Exacto con Fichas `A2` y Presupuesto `B2` |
|---|---|---|
| **Nodo 1 · Dispositivos Clientes** | `PWA Visitante` (`360–430 px`) + `Terminal POS Web` (`3` zonas). Salida exclusivamente `HTTPS 443 / TLS 1.3` y `WSS 443`. | **Exclusión `EXC-01` (`$0` CAPEX cliente)**; compatibilidad definida en `FT-SW-01` y capacitación en `CAP-01`. |
| **Nodo 2A · VPS Producción (`DO NYC`)** | `Nginx 1.24+` (Rate Limit `30 req/s`, `TLS 1.3`), `Backend NestJS 12 / Node 20` (`TCP 3000`), `Valkey/Redis <= 7.2.4` (`TCP 6379`). | **`FT-HW-01` (`HW-01`: `$230.400/m`)** + desarrollo módulos `M2..M8`. |
| **Nodo 2B · VPS Staging QA** | Réplica completa + Runner `k6` (`60` conc.) + escenario de restauración mensual S3 (`POL-DIS-02`, `RTO <= 4 h`). | **`FT-HW-01` (`HW-02`: `$96.000/m`)** + `M9` (QA) + `OP-01`. |
| **Nodo 3 · Persistencia VPC & S3** | `Managed PostgreSQL 15+` (`TCP 5432 + SSL` restringido a VPC privada desde `Nodo 2A`) + `Spaces S3 250 GiB` (`HTTPS 443` cron `03:00 a. m.`). | **`FT-HW-02` (`HW-03`: `$243.600/m` + `HW-04`: `$20.000/m`)**. |
| **Nodo 4 · SaaS Mensajería, DNS & CI/CD** | `Resend Pro` (`SMTP TLS 587 / HTTPS 443`), `Cloudflare DNS (.com)`, `GitHub Team CI/CD` (`SSH 22`), `Figma Pro`. | **`FT-SW-02` + `A4` (`LIC-01..04`: `$1.820.680` Año 1)**. |

---

## 5. Especificaciones Técnicas, Cumplimiento Legal y Capacidad (Remisión al Producto 1)

Las especificaciones técnicas completas que rigen contractualmente esta oferta residen y se verifican en la carpeta [`G3-P1-covaleda/`](../G3-P1-covaleda/README.md):
- **Fichas Técnicas (`A1`, `A2`):** `4` fichas normalizadas sin marcas obligatorias ([`02-fichas-tecnicas-diligenciadas.md`](../G3-P1-covaleda/02-fichas-tecnicas-diligenciadas.md)): **`FT-SW-01`** (`8` métricas: `p95 <= 1,5 s`, `60` concurrentes `0 %` 5xx, `0` dobles canjes, `bcrypt >= 12`, `TLS 1.3`, `WCAG >= 90`, `120 min`, `10 tablas 3FN`), **`FT-SW-02`** (`7` métricas email/DNS), **`FT-HW-01`** (`8` métricas IaaS Prod+Staging) y **`FT-HW-02`** (`8` métricas PostgreSQL VPC+S3).
- **Normatividad Legal (`A3`):** Cumplimiento verificable de **`Ley 1581 de 2012`** y **`Decreto 1074 de 2015`** (consentimiento opt-in y contrato de transmisión internacional art. `2.2.2.25.5.2`), **`Ley 23 de 1982` / `Ley 1450 de 2011 art. 28`**, **`Decisión Andina 351 de 1993`**, **`Ley 1273 de 2009`**, **`Ley 527 de 1999`** y estándares **`ISO/IEC 25010`**, **`ISO/IEC 27001:2022`** y **`W3C WCAG 2.2 AA`** ([`03-referente-tecnico-normatividad.md`](../G3-P1-covaleda/03-referente-tecnico-normatividad.md)).
- **Licenciamiento (`A4`) y Parámetros de Capacidad (`A5`):** `9` componentes y `16` dependencias auditadas sin copyleft viral ([`04-dimensionamiento-licencias.md`](../G3-P1-covaleda/04-dimensionamiento-licencias.md)), y `8` parámetros técnicos (`250` usr / `60` conc. / `3` zonas / `~1,5 GB` DB Año 1 / `~70 GB/m` ancho de banda vs `4 TB` / `99,5 %` mensual / `<= 1,5 s` / `RPO <= 24 h`, `RTO <= 4 h`) ([`05-condiciones-tecnicas.md`](../G3-P1-covaleda/05-condiciones-tecnicas.md)).
- **Trazabilidad de Evolución (`G1` / `G2-P1` → `G3`):** Se adopta la numeración consolidada de `RNF-01..10` de `G2-P1` (`RNF-05` Usabilidad, `RNF-06` Disponibilidad `08:00 a. m.–10:00 p. m.`, `RNF-08` Resiliencia `8` car.; `RN-01`: `1` cupón/promoción cada `24 h` con tope `3` activos en billetera) y se actualizan respecto a `G2-P1` la accesibilidad (`WCAG 2.1 AA → W3C WCAG 2.2 AA`), reinicio Docker (`< 3 s → <= 5 s` con healthcheck), S.O. (`Ubuntu 24.04 LTS`) y caché (`Redis 7.0 → Valkey / Redis <= 7.2.4 BSD-3`).

---

## 6. Metodología y Cronograma (EDT de `12` Tareas con Ruta Crítica Calculada)

Se adopta **SCRUM iterativo** en `6` sprints de `2` semanas (**`12` semanas = `60` días hábiles** en total), manteniendo las ceremonias y entregables verificables de [`G1-P1`](../../../../01-analysis/03-conceptual-model/04-evidence-learning/G1-P1-covaleda/01-caracterizacion-y-metodologia.md). El cálculo completo de red (**CPM — Critical Path Method**) arroja una **Ruta Crítica de `60` días hábiles exactos (`T1 → T2 → T5 → T6 → T7 → T9 → T10 → T11 → T12`)** sin holgura (`H = 0`):

| ID EDT | Tarea / Paquete de Trabajo (`>= 10`) | Duración (Días Háb.) | Predecesoras | Inicio (`ES`) | Fin (`EF`) | Inicio Tardío (`LS`) | Fin Tardío (`LF`) | Holgura (`H = LS-ES`) | ¿Ruta Crítica? | Hito / Pago Asociado |
| :---: |---|---:| :---: |---:|---:|---:|---:|---:| :---: |---|
| **T1** | Acta inicio, refinamiento alcance y prototipos UX/UI (`M1`) | `6` | `—` | `0` | `6` | `0` | `6` | **`0 d`** | **SÍ** | — |
| **T2** | Arquitectura `4` capas y DDL PostgreSQL `3FN` `10` tablas (`M2`) | `6` | `T1` | `6` | `12` | `6` | `12` | **`0 d`** | **SÍ** | — |
| **T3** | Aprovisionamiento VPS DO, DBaaS VPC y Spaces S3 (`M8a`) | `4` | `T1` | `6` | `10` | `36` | `40` | `30 d` | No | — |
| **T4** | Módulo Auth, `Ley 1581`, `bcrypt >= 12` y Resend (`M3`) | `6` | `T2` | `12` | `18` | `14` | `20` | `2 d` | No | **Hito 1 (Día 18 · Pago `30 %`)** |
| **T5** | Módulos Catálogo, Promociones y Caché Valkey/Redis `3` zonas (`M4`) | `8` | `T2` | `12` | `20` | `12` | `20` | **`0 d`** | **SÍ** | — |
| **T6** | Motor Cupones `RN-01..03` y Generación QR `HMAC-SHA256` (`M5`) | `10` | `T4, T5` | `20` | `30` | `20` | `30` | **`0 d`** | **SÍ** | — |
| **T7** | Terminal POS Canje Atómico (`FOR UPDATE`) y Bitácora (`M6`) | `10` | `T6` | `30` | `40` | `30` | `40` | **`0 d`** | **SÍ** | — |
| **T8** | Frontend PWA Visitante, Consola Admin y POS React `19` (`M7`) | `12` | `T4, T5` | `20` | `32` | `28` | `40` | `8 d` | No | — |
| **T9** | Nginx `TLS 1.3`, Cron S3 cifrado y despliegue Staging CI/CD (`M8b`) | `4` | `T3, T7, T8` | `40` | `44` | `40` | `44` | **`0 d`** | **SÍ** | **Hito 2 (Día 44 · Pago `40 %`)** |
| **T10** | QA Integrado: concurrencia `20` req, carga `60` conc. `k6` y `WCAG` (`M9`) | `10` | `T9` | `44` | `54` | `44` | `54` | **`0 d`** | **SÍ** | — |
| **T11** | Capacitación presencial locatarios y cajeros `3` zonas (`CAP-01`) | `3` | `T10` | `54` | `57` | `54` | `57` | **`0 d`** | **SÍ** | — |
| **T12** | Salida a Producción, Simulacro `RTO <= 4 h`, DNDA y Cierre (`M10`) | `3` | `T11` | `57` | `60` | `57` | `60` | **`0 d`** | **SÍ** | **Hito 3 (Día 60 · Pago `30 %`)** |

---

## 7. Equipo de Trabajo y Roles Asignados

Siguiendo la política de protección de datos del repositorio público, se asignan roles técnicos y dedicaciones sin publicar datos personales reales:

| Rol Técnico | Responsable / Identificador | Módulos Asignados (`EDT`) | Tarifa Referencia (`COP/h`) | Responsabilidad Principal |
|---|---|---|---:|---|
| **Líder Técnico / Arquitecto Backend & BD** | `@covaleda402` *(Autor)* | `T2`, `T5`, `T6`, `T12` (`M2`, `M4`, `M5`, `M10`) | `$45.000`–`$50.000` | Clean Architecture, DDL 3FN, `CanjeCuponFacade`, control de calidad, paso a producción y soporte S1/S2 (`OP-01`). |
| **Desarrollador Full-Stack Frontend/Auth & UX** | `Integrante Rol B` *(Equipo)* | `T1`, `T4`, `T7`, `T8` (`M1`, `M3`, `M6`, `M7`) | `$40.000`–`$45.000` | Prototipos Figma, `React 19 PWA`, accesibilidad `WCAG 2.2 AA`, `Auth Ley 1581` y escáner POS `html5-qrcode`. |
| **Ingeniero Cloud/DevOps & QA** | `Integrante Rol C` *(Equipo)* | `T3`, `T9`, `T10`, `T11` (`M8`, `M9`, `CAP-01`) | `$40.000`–`$45.000` | Droplets/VPC DigitalOcean, `Nginx TLS 1.3`, Cron S3 `AES-256`, pruebas `k6`/`Lighthouse`, simulacros `POL-DIS-02` y capacitación. |

---

## 8. Estructura de Costos y Precio de Venta (Remisión a `B2` y `B1`)

El presupuesto detallado con fórmulas vivas, separación de software/hardware, clasificación directo/indirecto y único/recurrente, trazabilidad por nodo del diagrama y flujo mensual a `36` meses reposa en [`02-presupuesto-sw-hw.xlsx`](./02-presupuesto-sw-hw.xlsx) (y resumen [`02-presupuesto-sw-hw.md`](./02-presupuesto-sw-hw.md)):

| Concepto Presupuestal (`7` Categorías) | Año 1 (`Sin IVA`) | `36 Meses` (`Sin IVA`) |
|---|---:|---:|
| **1. Talento Humano Construcción (`695 h`, `M1..M10`)** · *Software Directo Único* | `$ 29.925.000` | `$ 29.925.000` |
| **2. Licencias de Software y Servicios SaaS (`LIC-01..04`)** · *Software Directo* | `$ 1.820.680` | `$ 4.982.040` |
| **3. Hardware / Infraestructura Cloud Base (`FT-HW-01`: Prod + Staging DO)** · *Hardware Directo Recurrente* | `$ 3.916.800` | `$ 11.750.400` |
| **4. Nube DBaaS VPC, S3 y Operación (`FT-HW-02` + `OP-01` `12 h/m`)** · *HW `$3,16M` + SW `$6,48M`* | `$ 9.643.200` | `$ 28.929.600` |
| **5. Capacitación Locatarios `3` Zonas (`CAP-01`) y Garantía `90` días (`$0`)** · *Software Directo Único* | `$ 800.000` | `$ 800.000` |
| **6. Gastos Indirectos de Proyecto y Operación (`IND-01/02`)** · *Software Indirecto* | `$ 4.410.000` | `$ 8.730.000` |
| **SUBTOTAL COSTO BASE PROYECTO (Coincidente `100 %` con `A6`)** | **`$ 50.515.680`** | **`$ 85.117.040`** |
| **7. Reserva de Contingencia (`Suma Valores Esperados R1..R5` = `9,05 %`)** | **`$ 4.570.000`** | **`$ 4.570.000`** |
| **Costo Base Total + Contingencia (Sin IVA)** | `$ 55.085.680` | `$ 89.687.040` |
| **Margen Comercial Bruto (`20 % sobre Precio de Venta`: `Costo/(1-0,20) - Costo`)** | `$ 13.771.420` | `$ 22.421.760` |
| **Precio de Venta Ofertado Antes de IVA** | **`$ 68.857.100`** | **`$ 112.108.800`** |
| **IVA `19 %` (Aplicado al final sobre valor gravable con contingencia; 36m suma IVAs anuales redondeados `+$1 COP` vs `19 %` directo `$21.300.672`)** | `$ 13.082.849` | `$ 21.300.673` |
| **TOTAL PRECIO OFERTADO AL CLIENTE (`IVA 19 % INCLUIDO`)** | **`$ 81.939.949`** | **`$ 133.409.473`** |
| **Verificación Tope Año 1 Variante C (`$110.000.000 COP`)** | **`CUMPLE` (Holgura: `$28.060.051` = `25,5 %` debajo)** | — |

---

## 9. Matriz de Riesgos Cuantificada (`6` Riesgos · `Anexo B`)

El cálculo financiero en la pestaña `3_Riesgos_Contingencia` de `02-presupuesto-sw-hw.xlsx` es **exactamente igual** al de esta tabla. Se decide cubrir con reserva económica los riesgos críticos/activos `R1..R5` (`$4.570.000 = 9,05 %` dentro del rango referencial `5 %–15 %`) y absorber `R6` mediante gestión operativa sin caja:

| N.º | Riesgo | Causa Raíz | Prob. (`%`) | Impacto (`$`) | Valor Esperado (`$`) | ¿Reserva? | Estrategia de Respuesta (`Evitar / Mitigar / Transferir / Aceptar`) | Responsable |
| :---: |---|---|---:|---:|---:| :---: |---|---|
| **R1** | Retraso integración transaccional `SELECT...FOR UPDATE` + cámara QR multi-dispositivo | Variedad de navegadores/cámaras iOS/Android en cajas de locales | `20 %` | `$ 8.000.000` | `$ 1.600.000` | **Sí** | **Mitigar:** pruebas tempranas en dispositivos reales en Sprint 2 y uso obligatorio de código manual `8` car. (`RNF-08`). | Líder Técnico |
| **R2** | Incremento cambiario `TRM > $4.000 COP/USD` en nube/SaaS Año 1 | Volatilidad macroeconómica COP/USD sobre `USD $2.225/año` | `30 %` | `$ 1.200.000` | `$ 360.000` | **Sí** | **Aceptar activamente:** provisión de cobertura TRM en reserva para evitar traslado de variación menor al cliente en Año 1. | `@covaleda402` |
| **R3** | Picos de tráfico `> 60` concurrentes en lanzamientos o fines de semana festivos | Campañas simultáneas en `3` zonas superando capacidad base | `25 %` | `$ 3.600.000` | `$ 900.000` | **Sí** | **Mitigar:** caché agresiva `Valkey/Redis` para lecturas de catálogo + escalamiento vertical temporal de Droplet DigitalOcean. | Ing. Cloud |
| **R4** | Hallazgos críticos en auditoría `Ley 1581`, `OWASP` o `WCAG 2.2` en QA final | Brechas tardías en consentimiento, mascaramiento PII o contraste AA | `15 %` | `$ 9.000.000` | `$ 1.350.000` | **Sí** | **Evitar / Mitigar:** listas de chequeo automáticas en CI (`Lighthouse >= 90` y pruebas auth) ejecutadas desde el Sprint 1. | Ing. QA |
| **R5** | Fallo de entregabilidad `SPF/DKIM/DMARC` o bloqueo SMTP en envío de recuperación | Filtros antispam corporativos en despliegue inicial (`RF-03`) | `15 %` | `$ 2.400.000` | `$ 360.000` | **Sí** | **Mitigar / Transferir parcialmente:** usar API dedicada `Resend Pro` precalentada + failover SMTP documentado. | Ing. DevOps |
| **R6** | Demora de locatarios entregando catálogo o ausencia corta de un desarrollador | Retraso de comercios con fotos/menús o incapacidad médica breve | `20 %` | `$ 2.400.000` | `$ 480.000` | **No** *(sin caja)* | **Mitigar operativamente:** plantillas precargadas y holgura de tareas (`T8 = 8 d` / `T4 = 2 d`) sin requerir reserva financiera. | Scrum Master |
| **TOTAL** | — | — | — | `$ 26.600.000` | **`$ 5.050.000` total (`$ 4.570.000` cubierto)** | `5 / 6` | **Reserva activa transferida al presupuesto `B2` = `$ 4.570.000` (`9,05 %`)** | — |

---

## 10. Garantías, Soporte Post-Despliegue y ANS / SLA

- **Garantía de Software (`90` días calendario):** Corrección sin costo de cualquier defecto de programación o discrepancia funcional respecto a `RF-01..20` y `RNF-01..10` tras el acta de entrega final en Producción.
- **Operación, Mantenimiento y Soporte Mensual (`OP-01`: `12 h/mes`):** Incluye monitoreo continuo `24/7` sobre `/api/health`, renovación automatizada `TLS 1.3`, gestión de respaldos diarios S3 `AES-256` (`POL-DIS-01`) y **simulacro mensual cronometrado de restauración en Staging (`POL-DIS-02`)**.
- **Resumen del ANS (`Parte C` de [`06-contrato-tor-ans.md`](./06-contrato-tor-ans.md)):** Disponibilidad mensual **`>= 99,5 %`** (máx. `216 min` / `3,6 h` en `08:00 a. m.–10:00 p. m.`, crédito `5 %` por tramo de `0,5 %` incumplido); latencia POS **`p95 <= 1,5 s`** bajo `60` concurrentes; respuesta crítica **S1 `<= 1 h`** (resolución `<= 4 h`); **`RPO <= 24 h`** y **`RTO <= 4 h`**.

---

## 11. Condiciones Comerciales y Propiedad Intelectual

1. **Forma e Hitos de Pago (`B6 #5`):** `30 %` (`$24.581.985` c/IVA Año 1) contra acta de inicio, arquitectura y especificaciones aprobadas (`Hito 1`); `40 %` (`$32.775.980`) contra entrega funcional integrada en `Staging` superando concurrencia (`Hito 2`); `30 %` (`$24.581.984`) contra despliegue productivo, capacitación y acta final (`Hito 3`). *(Componentes recurrentes operacionales mensuales pueden facturarse en cuotas mensuales iguales post-salida según acuerdo contractual).*
2. **Propiedad Intelectual (`Ley 23/1982 art. 20 mod. art. 28 Ley 1450/2011` y `Decisión 351`):** Contra pago total, el proponente **cede por escrito al contratante los derechos patrimoniales** sobre los módulos personalizados de Nuvora (territorio Colombia, plazo indefinido) y otorga **licencia de uso no exclusiva** sobre las utilidades base reutilizables, respetando los derechos morales (`art. 30`) y el cumplimiento de terceros (`THIRD_PARTY_NOTICES.md`). Incluye apoyo al registro declarativo ante la **DNDA**.
3. **Datos Personales (`Ley 1581/2012` y `Decreto 1074/2015`):** El Centro Comercial actúa como **Responsable** y el proponente / DigitalOcean como **Encargados** bajo **Contrato de Transmisión de Datos (`art. 2.2.2.25.5.2`)** y acuerdo de confidencialidad mutua (`NDA`).
4. **Control de Cambios:** Cualquier funcionalidad nueva fuera de los `20 RF` (`ej. pasarelas o domicilios`) se cotizará por separado sin usar la reserva de contingencia, la cual aplica únicamente a riesgos listados en la Sección `9`.

---

## 12. Vigencia de la Oferta y Anexos

La presente propuesta técnica y económica **`v1.0`** tiene vigencia de **`30` días calendario** contados desde su fecha de emisión (`2026-12-01` hasta `2026-12-31`).

**Anexos Trazables del Portafolio:**
- **Anexo 1 (`G3-P1` Especificaciones):** [`README.md`](../G3-P1-covaleda/README.md) · [`02-fichas-tecnicas-diligenciadas.md`](../G3-P1-covaleda/02-fichas-tecnicas-diligenciadas.md) · [`03-referente-tecnico-normatividad.md`](../G3-P1-covaleda/03-referente-tecnico-normatividad.md) · [`04-dimensionamiento-licencias.md`](../G3-P1-covaleda/04-dimensionamiento-licencias.md) · [`05-condiciones-tecnicas.md`](../G3-P1-covaleda/05-condiciones-tecnicas.md) · [`06-estimacion-condiciones-economicas.xlsx`](../G3-P1-covaleda/06-estimacion-condiciones-economicas.xlsx).
- **Anexo 2 (`G3-P2` Finanzas y Arquitectura):** [`01-analisis-comparativo-proveedores.xlsx`](./01-analisis-comparativo-proveedores.xlsx) · [`02-presupuesto-sw-hw.xlsx`](./02-presupuesto-sw-hw.xlsx) · [`03-diagrama-despliegue-ajustado.drawio`](./03-diagrama-despliegue-ajustado.drawio) · [`06-contrato-tor-ans.md`](./06-contrato-tor-ans.md).
- **Anexo 3 (`G1` y `G2` Arquitectura Base):** Casos de Uso y Mockups [`G1-P2`](../../../../01-analysis/03-conceptual-model/04-evidence-learning/G1-P2-covaleda/README.md), Vistas 4 capas y Componentes [`G2-P1`](../../../06-architecture/04-evidence-learning/G2-P1-covaleda/README.md), Modelo 3FN y DDL SQL [`G2-P2`](../../../06-architecture/04-evidence-learning/G2-P2-covaleda/README.md).
