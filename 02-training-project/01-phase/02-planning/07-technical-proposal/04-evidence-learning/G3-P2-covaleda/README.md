# G3 · Propuesta técnica · README de entrega

## 1. Identificación

| Campo | Valor |
|---|---|
| Producto | **P2 Propuesta técnica y validación (`RAP 593062` y `RAP 593061`)** |
| Usuario de GitHub del autor | `@covaleda402` |
| Ficha | `3413974` |
| Variante del escenario asignada (A, B, C o D) | **Variante C** (`250` usuarios totales, `60` concurrentes pico, `3` zonas/sedes, `99,5 %` disponibilidad mensual, tope Año 1 `$110.000.000 COP`, TRM `$4.000 COP/USD`) |
| Caso de estudio (nombre del proyecto de mi fork) | **Nuvora** — Plataforma Transaccional Gastronómica (Caso: Centro Comercial San Pedro Plaza, Neiva) |
| Fecha de la última actualización | `2026-12-04` |
| Plazo de entrega | A más tardar el sábado 5 de diciembre de 2026 a las 6:00 a. m. |

## 2. Qué reutilicé de mi trabajo del año

| Artefacto de este producto | Archivo de origen en mi fork (ruta) | Cómo lo reutilicé |
|---|---|---|
| **B1. Comparativo y TCO proveedores** | `02-training-project/01-phase/02-planning/07-technical-proposal/04-evidence-learning/G3-P1-covaleda/02-fichas-tecnicas-diligenciadas.md` (`FT-HW-01`, `FT-HW-02`) | Usé los requisitos medibles exactos de cómputo VPS (`4vCPU/8GB` Prod + `2vCPU/4GB` Staging) y BD VPC + S3 (`>= 60 GB` + `>= 250 GB`) como línea base normalizada para cotizar y comparar `3` proveedores reales por categoría. |
| **B2. Presupuesto SW/HW** | `02-training-project/01-phase/02-planning/07-technical-proposal/04-evidence-learning/G3-P1-covaleda/06-estimacion-condiciones-economicas.xlsx` (`A6`)<br>`02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P1-covaleda/06-vista-despliegue.md` | Mantuve intacto el subtotal base de `A6` (`$50.515.680` Año 1) y ligué cada fila presupuestal a los nodos arquitectónicos de despliegue (`Nodo 1` exclusión E2, `Nodos 2A, 2B, 3 y 4`). |
| **B3. Diagrama de Despliegue Ajustado** | `02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P1-covaleda/06-vista-despliegue.drawio` | Reutilicé el diagrama UML de `3` nodos de `G2-P1` y lo evolucioné a un diagrama editable `.drawio` + `.svg` adaptado a `Variante C` (incorporando `3` zonas en Nodo 1, `VPS Staging Nodo 2B` para `POL-DIS-02`, fijación `Valkey/Redis <= 7.2.4` y `Nodo 4` SaaS/CI/CD). |
| **B3. Propuesta Técnica (`v1.0`)** | `02-training-project/01-phase/01-analysis/03-conceptual-model/04-evidence-learning/G1-P1-covaleda/01-caracterizacion-y-metodologia.md`<br>`02-training-project/01-phase/01-analysis/03-conceptual-model/04-evidence-learning/G1-P2-covaleda/07-informe-analisis-trazabilidad.md`<br>`02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P1-covaleda/03-patrones-diseno.md` | Integré el entendimiento de necesidad (`San Pedro Plaza`), alcance (`20 RF`, `10 RNF`, exclusión de pasarelas y domicilios), metodología SCRUM (`12` semanas), patrones `Strategy`/`Facade` y trazabilidad `G2` dentro de las `12` secciones de la oferta. |
| **B6. Contrato, ToR y ANS** | `02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P2-covaleda/06-politicas-seguridad-datos.md`<br>`02-training-project/01-phase/02-planning/07-technical-proposal/04-evidence-learning/G3-P1-covaleda/03-referente-tecnico-normatividad.md` | Convertí las políticas técnicas internas (`POL-INT/CON/DIS`) y requisitos legales (`Ley 1581`, `Decreto 1074`, `Ley 23/1982`) en `14` cláusulas verificables de contrato, `9` requisitos ToR (`incl. ToR-09 CSV v1.1`) y `4` métricas cuantitativas ANS (`99,5 %`, `p95 <= 1,5 s`, S1 `<= 1 h`, `S2 <= 2 h` pico, `RPO/RTO`). |

Si algún artefacto no existe en mi fork, indicar de dónde tomé el punto de partida: **El análisis comparativo de proveedores (`B1`), la hoja de presupuesto con reserva ligada a valores esperados, margen y flujo a 36 meses (`B2`), la matriz de riesgos `Anexo B` y el cronograma CPM con ruta crítica (`B3`), el guion de negociación con BATNA (`B4`), y el formato de acta/control de cambios (`B5`/`B7`) se construyeron desde cero aplicando `Rubricas_G3.md`.** *(No se utilizó ningún archivo de la carpeta `03-execute/`.)*

## 3. Qué ajusté o construí desde cero

| Artefacto | Qué cambié o construí | Por qué (necesidad del caso o criterio de la rúbrica) |
|---|---|---|
| **B1 (`01-analisis-comparativo-proveedores.*`)** | Comparé `DigitalOcean`, `Vultr` (*High Performance AMD* `4 vCPU/8 GB/180 GB NVMe`) y `AWS` (`Lightsail` y `RDS+S3`) contra `FT-HW-01/02` con matriz de `5` criterios (`100 %`), sincronizando puntajes exactos de `=SUMPRODUCT` (`3,25`, `4,05`, `3,05`), explicando normalización `100 GB gp3` / `t4g` burstable y `TCO 36 m` completo. | Cumplir `C1` y justificar con precisión financiera (`ahorro $1.065.600 COP` a 36 m) la selección unificada de DigitalOcean NYC. |
| **B2 (`02-presupuesto-sw-hw.*`)** | Construí libro de `4` pestañas con `7` categorías, separación `SW/HW` vía `SUMIFS` (separando `HW-03/04` y `OP-01` de Cat. `4`), trazabilidad 1:1 a los `5` nodos del diagrama (`EXC-01` para `Nodo 1`), contingencia vinculada por fórmula exacta a la matriz de riesgos `B3` (`$4.570.000 = 9,05 %`), margen declarado `20 % s/precio` (`Costo / (1 - 0,20)`), IVA `19 %` al final (`$81.939.949 COP` Año 1; nota de redondeo `+$1 COP` a `36m`), flujo mes a mes a `36` meses y sección de control de cambios `v1.1` (`$0 COP` de variación neta). | Cumplir `C2`, `C6` y `Anexo D` manteniendo consistencia exacta peso a peso con `A6`, validación `v1.1` y respeto del tope `$110M` (`25,5 %` debajo). |
| **B3 (`03-diagrama-despliegue-ajustado.*` y `03-propuesta-tecnica-v1.0.*`)** | Evolucioné el diagrama `G2-P1/06` sin cruces de líneas (incorporando `Staging Nodo 2B` y `SaaS Nodo 4`) y compilé la Propuesta `v1.0` (`7` páginas PDF / Markdown) con `12` secciones, `EDT` de `12` tareas con cálculo CPM completo (`60` días hábiles, `H = 0` en ruta crítica), `6` riesgos (`Anexo B`) y nota de transición `G1/G2 → G3`. | Cumplir `C3` (`6` a `12` páginas reales, `12` secciones, diagrama ajustado propio, EDT + ruta crítica y coherencia total con `P1`/`B2`). |
| **B4 (`04-presentacion-contraparte.md`)** | Estructuré `10` diapositivas / guion de `10` minutos declarando objetivo, posición ideal, mínima y MAAN/BATNA, flujo centrado en cliente y `4` objeciones anticipadas con cifras de `B2`/`B3`. | Cumplir `C4` preparando la sustentación formal ante contraparte real. |
| **B5 y B7 (`05-acta-validacion.md` y `07-propuesta-tecnica-v1.1.md`)** | Documenté la sesión real de validación en Google Meet (`2026-12-03 · 00:00–01:15 COT`, sala `tev-tvev-kej`, exposición Nuvora `00:39–00:52 COT`) con contraparte **`@MAET211`**, registré las `4` sugerencias (`SUG-01..SUG-04`), los `2` ajustes técnicos + saneamiento y el rechazo `SUG-04`, adjunté el enlace oficial al **[GitHub Issue #1](https://github.com/covaleda402/ADSO-3413974/issues/1)** y propagué `v1.1` en `B2`, `B6` y `B7`. | Cumplir `Rubricas_G3.md` `§2`, `C5` y `C6` con fecha real anterior a entrega, contraparte distinta del autor, ajustes propagados y confirmación escrita pública verificable en GitHub. |
| **B6 (`06-contrato-tor-ans.md`)** | Actualicé el documento base (`commit 045f777` + `75024b2`) con cifras de `Variante C` (`$81.939.949 c/IVA`, ruta crítica `T1→T2→T5→...→T12` corregida en Cláusula `6`) y propagué los ajustes **`v1.1`**: facturación mes vencido (`Mes 4–12`), **`ToR-09` CSV semanal `3` zonas**, **`ANS-01` ventana `1 h` (`02:30–03:30 a. m.`)** y **`ANS-03 S2 <= 2 h` pico (`vie–dom 12:00 m.–8:00 p. m.`)**. | Cumplir `C6` y `C7` sincronizando contrato (`14` ítems), ToR (`9` requisitos) y ANS (`4` métricas medibles) con la versión `v1.1`. |

## 4. Enlaces a los entregables

- [x] B1. Análisis comparativo de proveedores (`2` categorías, `3` alternativas c/u, TCO 36m): [`01-analisis-comparativo-proveedores.xlsx`](./01-analisis-comparativo-proveedores.xlsx) y [`01-analisis-comparativo-proveedores.md`](./01-analisis-comparativo-proveedores.md)
- [x] B2. Presupuesto de software y hardware (fórmulas vivas, trazabilidad nodos, margen e IVA): [`02-presupuesto-sw-hw.xlsx`](./02-presupuesto-sw-hw.xlsx) y [`02-presupuesto-sw-hw.md`](./02-presupuesto-sw-hw.md)
- [x] B3. Propuesta técnica (`12` secciones, `7` páginas PDF, diagrama propio ajustado) versión `1.0`: [`03-propuesta-tecnica-v1.0.pdf`](./03-propuesta-tecnica-v1.0.pdf), [`03-propuesta-tecnica-v1.0.md`](./03-propuesta-tecnica-v1.0.md), [`03-diagrama-despliegue-ajustado.svg`](./03-diagrama-despliegue-ajustado.svg) y [`03-diagrama-despliegue-ajustado.drawio`](./03-diagrama-despliegue-ajustado.drawio)
- [x] B4. Presentación a la contraparte (`10` diapositivas / `10` min + BATNA + `4` objeciones): [`04-presentacion-contraparte.md`](./04-presentacion-contraparte.md)
- [x] B5. Acta de validación *(Sesión Meet `2026-12-03 · 00:00–01:15 COT`, sala `tev-tvev-kej` con `@MAET211` + confirmación escrita en [Issue #1](https://github.com/covaleda402/ADSO-3413974/issues/1))*: [`05-acta-validacion.md`](./05-acta-validacion.md)
- [x] B6. Lista de verificación contractual, matriz ToR y ANS (`14 / 9 / 4` · `v1.1`): [`06-contrato-tor-ans.md`](./06-contrato-tor-ans.md)
- [x] B7. Propuesta ajustada versión `1.1` con control de cambios *(Propagada a `B2`, `B6` y `B7` con cierre verificado en [Issue #1](https://github.com/covaleda402/ADSO-3413974/issues/1))*: [`07-propuesta-tecnica-v1.1.md`](./07-propuesta-tecnica-v1.1.md)

## 5. Autoevaluación de mínimos (marca solo lo que verificaste)

Los mínimos y las rúbricas están en `Rubricas_G3.md` (carpeta `03-support-material` de esta actividad).

| Mínimo | Mi conteo |
|---|---|
| [P2] Alternativas por categoría / criterios que suman `100 %` | `3` alternativas en cada una de `2` categorías (`6` en total) / **sí** (`=SUM = 100,0 %`) |
| [P2] Riesgos en la matriz (`6` o más) / tareas de la EDT (`10` o más, con duración y predecesoras) | `6` riesgos (`Anexo B`, `$4.570.000` reserva) / `12` tareas con duración, predecesoras, hitos y `CPM` (`60` días) |
| [P2] Sugerencias clasificadas (`4` o más) / ajustes de parámetros (`2` o más) | `4` sugerencias (`SUG-01..SUG-04`, incl. `1` rechazada) / `3` ajustes cuantificados — **Confirmado en [Issue #1](https://github.com/covaleda402/ADSO-3413974/issues/1)** (`@MAET211`) |
| [P2] Fecha del acta de validación (anterior a la entrega) | **`2026-12-03` (`00:00–01:15 COT`, sala `tev-tvev-kej`, anterior al cierre `2026-12-05 06:00 a. m.`)** |
| Mis hojas de cálculo usan fórmulas | **sí** (`01-analisis-comparativo-proveedores.xlsx` y `02-presupuesto-sw-hw.xlsx` verificados con `0` errores en Excel COM) |

## 6. Historial de trabajo

| Fecha | Qué hice ese día | Commits |
|---|---|---|
| `2026-12-01` | Creación inicial de `B6` (lista de `14` cláusulas contractuales, `8` ToR y `4` métricas ANS base). | `045f777` |
| `2026-12-02` | Publicación de `B1`, `B2` (`774a34a`), diagrama ajustado y propuesta `v1.0` `Markdown`+`PDF`, `B4` y actualización `ANS` `B6` (`75024b2`); posteriormente, saneamiento de textos `.xlsx`, sincronización de puntajes `B1`, corrección de ruta crítica en `B6` y preparación previa a reunión. | `774a34a`, `75024b2` |
| `2026-12-03` | Exposición y validación en Google Meet (`00:00–01:15 COT`, sala `tev-tvev-kej`, exposición Nuvora `00:39–00:52 COT`) ante `@MAET211`, registro de acuerdos `SUG-01..SUG-04` en `B5`, propagación de ajustes `v1.1` en `B2`, `B6` (`ToR-09`, `ANS-01`, `ANS-03`) y `B7`. | *(consolidado en cierre `2026-12-04`)* |
| `2026-12-04` | Cierre formal con [GitHub Issue #1](https://github.com/covaleda402/ADSO-3413974/issues/1) publicado por `@MAET211` (`00:06 COT`), auditoría E2E de coherencia `G1/G2 → G3` (`local_comercial` en `ToR-09`), verificación de fórmulas Excel COM y enlaces externos. | *(listo para commits finales)* |

## 7. Fuentes consultadas

| Fuente (nombre y enlace) | Fecha de consulta | Para qué la usé |
|---|---|---|
| DigitalOcean Pricing (`https://www.digitalocean.com/pricing`) | `2026-12-01` | Tarifas reales Droplets Prod/Staging, Managed PostgreSQL y Spaces S3 (`B1`, `B2`). |
| Vultr Pricing (`https://www.vultr.com/pricing/`) | `2026-12-01` | Alternativa Cloud High Frequency, Managed Postgres y Object Storage (`B1`). |
| AWS Lightsail (`https://aws.amazon.com/lightsail/pricing/`), RDS (`https://aws.amazon.com/rds/postgresql/pricing/`) y S3 (`https://aws.amazon.com/s3/pricing/`) | `2026-12-01` | Verificación bundle `4 vCPU` (`16 GB` `$84`), `db.t4g.medium us-east-1` (`$0,065/h`) y S3 Standard (`B1`). |
| Confirmación escrita de contraparte en GitHub Issue (`https://github.com/covaleda402/ADSO-3413974/issues/1`) | `2026-12-04` | Ratificación formal por `@MAET211` de la sesión Meet `2026-12-03` y acuerdos `SUG-01..SUG-04` para cierre de `B5` y `B7`. |
| Referentes legales (`Ley 1581/2012`, `Decreto 1074/2015`, `Ley 23/1982`, `Ley 1450/2011`, `Decisión 351`, `Ley 1273`, `Ley 527`) | `2026-11-30` | Cláusulas de propiedad intelectual, transmisión de datos y soporte probatorio en `B3` y `B6`. |

## 8. Uso de herramientas de IA (declaración)

| Herramienta | Para qué la usé | Qué parte del producto | Cómo verifiqué el resultado |
|---|---|---|---|
| **Antigravity (Asistente IA)** | Estructuración de libros Excel (`B1`, `B2`) vía COM, cálculo CPM del cronograma, maquetación SVG/PDF (`B3`) y verificación de coherencia frente a `G1`/`G2`/`P1`. | `B1`, `B2`, diagrama y PDF `B3`, guion `B4`, actualización `B6` y consolidación `B5`/`B7`. | Verifiqué todas las tarifas públicas en portales cloud el `2026-12-01` (re-verificadas `2026-12-03/04`), confirmé `0` errores de fórmula en Excel COM, validé visualmente diagrama/PDF, comprobé la sesión real Meet (`2026-12-03`, sala `tev-tvev-kej`) y verifiqué la confirmación pública en `Issue #1` de `@MAET211`. |

## 9. Declaración de autoría

Declaro que este producto es de mi autoría, que lo elaboré reutilizando y ajustando el trabajo que realicé durante el año en mi fork, que las fuentes están citadas, que los usos de IA están declarados arriba y que puedo explicar cada decisión y cada cálculo en la verificación oral del sábado 5 de diciembre de 2026. Si trabajé con compañeros de equipo, lo indico aquí: **Todos los análisis comparativos, cálculos financieros de presupuesto y TCO, diagrama ajustado de despliegue, matriz de riesgos y redacción de esta entrega `G3-P2-covaleda` fueron elaborados individualmente por `@covaleda402` bajo la Variante C.** *(La sesión de validación `B5` se ejecutó en Google Meet el `2026-12-03` con `@MAET211` como contraparte real, confirmada por escrito en [GitHub Issue #1](https://github.com/covaleda402/ADSO-3413974/issues/1)).*

Declaro además que no incluí datos personales reales ni documentos reales de terceros en este repositorio público.

Usuario de GitHub: `@covaleda402` · Fecha: `2026-12-04`
