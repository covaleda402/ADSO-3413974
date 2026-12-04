# G3 · Propuesta técnica · README de entrega

## 1. Identificación

| Campo | Valor |
|---|---|
| Producto | **P1 Especificaciones técnicas (`RAP 593060`)** |
| Usuario de GitHub del autor | `@covaleda402` |
| Ficha | `3413974` |
| Variante del escenario asignada (A, B, C o D) | **Variante C** (`250` usuarios totales, `60` concurrentes pico, `3` zonas/sedes, `99,5 %` disponibilidad mensual, tope Año 1 `$110.000.000 COP`, TRM `$4.000 COP/USD`) |
| Caso de estudio (nombre del proyecto de mi fork) | **Nuvora** — Plataforma Transaccional Gastronómica (Caso: Centro Comercial San Pedro Plaza, Neiva) |
| Fecha de la última actualización | `2026-12-02` |
| Plazo de entrega | A más tardar el sábado 5 de diciembre de 2026 a las 6:00 a. m. |

## 2. Qué reutilicé de mi trabajo del año

| Artefacto de este producto | Archivo de origen en mi fork (ruta) | Cómo lo reutilicé |
|---|---|---|
| **A2. Fichas técnicas (`FT-SW-01/02`, `FT-HW-01/02`)** | `02-training-project/01-phase/01-analysis/03-conceptual-model/04-evidence-learning/G1-P1-covaleda/04-matriz-requisito-caso-uso.md`<br>`02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P1-covaleda/06-vista-despliegue.md`<br>`02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P2-covaleda/04-diccionario-de-datos.md` | Extraje el inventario de requisitos (`RF-01..20`, `RNF-01..10` en numeración consolidada `G2-P1`), los nodos físicos de despliegue (`Nodo 1`, `Nodo 2`, `Nodo 3`) y el esquema `3FN` (`10` tablas / `64` columnas) para aterrizarlos en `4` fichas sin marcas comerciales con `7–8` parámetros medibles cada una bajo `Variante C` (explicitando ajustes `WCAG 2.1 → 2.2`, `restart <= 5 s` y `Redis <= 7.2.4/Valkey`). |
| **A3. Referente técnico y normatividad** | `02-training-project/01-phase/01-analysis/03-conceptual-model/04-evidence-learning/G1-P2-covaleda/07-informe-analisis-trazabilidad.md`<br>`02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P1-covaleda/04-arquitectura-decisiones-rnf.md`<br>`02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P2-covaleda/06-politicas-seguridad-datos.md` | Separé las reglas internas del proyecto (`RN-01..07`, regla de oro 4 capas y políticas `POL-INT/CON/DIS`) de la normatividad legal externa colombiana y estándares técnicos internacionales exigidos por `C3`. |
| **A4. Dimensionamiento de licencias** | `02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P1-covaleda/01-ficha-interpretacion-plataforma.md`<br>`02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P1-covaleda/06-vista-despliegue.md` | Tomé la pila tecnológica definida (`NestJS`, `React`, `TypeScript`, `PostgreSQL 15+`, `Redis 7.0`, `Nginx`, `Docker`) para construir el cálculo paramétrico por variante, auditoría real en `npmjs.org` y decisión de licenciamiento propio. |
| **A5. Condiciones técnicas** | `02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P1-covaleda/01-ficha-interpretacion-plataforma.md`<br>`02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P2-covaleda/06-politicas-seguridad-datos.md` | Partí de `RNF-01` (`<= 1,5 s`), `RNF-06` (`99,5 %`) y `POL-DIS-01/02` (backup 3 a. m. + simulacro Staging) para derivar fórmulas de almacenamiento, crecimiento `35 %/año`, ancho de banda, `RPO` y `RTO` bajo `250/60/3`. |
| **A6. Condiciones económicas** | `02-training-project/01-phase/01-analysis/03-conceptual-model/04-evidence-learning/G1-P2-covaleda/07-informe-analisis-trazabilidad.md` | Utilicé los `20` RF y los `6` componentes funcionales (`G2-P1/05`) para estructurar la estimación Bottom-Up de esfuerzo en `10` módulos de desarrollo (`695 h`). |

Si algún artefacto no existe en mi fork, indicar de dónde tomé el punto de partida: **La plantilla `A1` (`01-formato-ficha-tecnica.md`), las normas legales de `A3` (Ley 1581/2012, Decreto 1074/2015, Ley 23/1982, Decisión 351/1993, Ley 1273/2009), el análisis de licenciamiento/dependencias de `A4` y la hoja financiera con fórmulas `A6` no existían previamente en `G1`/`G2`, por lo que se diseñaron desde cero siguiendo los lineamientos de `Rubricas_G3.md` y fuentes oficiales.** *(No se utilizó ningún archivo de la carpeta `03-execute/`.)*

## 3. Qué ajusté o construí desde cero

| Artefacto | Qué cambié o construí | Por qué (necesidad del caso o criterio de la rúbrica) |
|---|---|---|
| **A1 (`01-formato-ficha-tecnica.md`)** | Diseñé plantilla propia de `14` campos con guía de llenado en tabla Markdown real (y corregí la renderización del Campo `07` tras el primer commit). | Cumplir criterio `C1` (`>= 12` campos, estándar `ISO/IEC/IEEE 29148` e `ISO/IEC 25010`, valor, unidad y verificación objetiva). |
| **A2 (`02-fichas-tecnicas-diligenciadas.md`)** | Construí `4` fichas (`FT-SW-01` propio, `FT-SW-02` SaaS correo/DNS, `FT-HW-01` VPS Prod+Staging, `FT-HW-02` DBaaS VPC+S3) con `7` a `8` métricas verificables cada una, eliminando marcas obligatorias, explicitando exclusión `Nodo 1` y documentando la transición `G1/G2 → G3` (`RNF-05..08`, `RN-01`, `WCAG 2.2`, `<= 5 s`). | Cumplir `C2` (`>= 4` fichas, `>= 6` métricas medibles, sin atadura de marca) e incorporar **Variante C** (`250/60/3/99,5 %`). |
| **A3 (`03-referente-tecnico-normatividad.md`)** | Construí tabla legal verificada con `6` referentes legales/estándares (`Ley 1581/2012`, `Decreto 1074/2015`, `Ley 23/1982 + Ley 1450/2011`, `Decisión Andina 351/1993`, `Ley 1273/2009`, `Ley 527/1999`) + `ISO 25010/27001/WCAG 2.2`, separados explícitamente de las políticas internas `G1/G2`. | Cumplir `C3` distinguiendo transmisión vs transferencia internacional (`Decreto 1074 art. 2.2.2.25.5.2`) y separando normativa legal de reglas internas. |
| **A4 (`04-dimensionamiento-licencias.md`)** | Completé matriz de `9` componentes parametrizados a `Variante C`, verifiqué `12` paquetes npm + `4` motores base, detecté alerta crítica `Redis >= 7.4` (`RSALv2/SSPLv1/AGPLv3` vs `<= 7.2.4 / Valkey BSD-3`), reemplacé Figma/GitHub/Resend por licencias comerciales (`$1.820.680 COP/año 1`) y definí Licencia Propietaria Comercial Mixta para Nuvora. | Cumplir `C4` eliminando licencias educativas/gratuitas incompatibles con oferta comercial y cuantificando costo en COP (`12 m` y `36 m`). |
| **A5 (`05-condiciones-tecnicas.md`)** | Derivación matemática desde cero de `8` parámetros técnicos (`U_tot=250`, `U_conc=60`, `Sedes=3`, almacenamiento BD/S3, ancho de banda `4 TB`, disponibilidad `99,5 % = <= 216 min/mes`, latencia `<= 1,5 s`, `RPO <= 24 h / RTO <= 4 h`). | Cumplir `C5` asegurando coherencia 100 % entre `Variante C`, `A2` y `G2-P1/P2`. |
| **A6 (`06-estimacion-condiciones-economicas.xlsx` y `.md`)** | Construí libro Excel con fórmulas vivas (`=SUM`, `=SUMIFS`, `=ROUND`, `=IF`), `10` módulos Bottom-Up (`695 h = $29.925.000`), clasificación Directo/Indirecto, Único/Recurrente y Software/Hardware a `12 m` (`$66.125.025 c/IVA`) y `36 m`, banda `-10 % / +20 %` y verificación de tope `<= $110.000.000`. | Cumplir `C6` y `Anexo D` (IVA `19 %` al final sobre subtotal + contingencia, TRM `$4.000`, cero cifras quemadas). |

## 4. Enlaces a los entregables

- [x] A1. Formato de ficha técnica: [`01-formato-ficha-tecnica.md`](./01-formato-ficha-tecnica.md)
- [x] A2. Fichas técnicas diligenciadas (`4` fichas, `7–8` características medibles c/u): [`02-fichas-tecnicas-diligenciadas.md`](./02-fichas-tecnicas-diligenciadas.md)
- [x] A3. Referente técnico (`6` referentes legales verificados + `3` estándares + sección interna separada): [`03-referente-tecnico-normatividad.md`](./03-referente-tecnico-normatividad.md)
- [x] A4. Dimensionamiento de licencias e inventario de dependencias: [`04-dimensionamiento-licencias.md`](./04-dimensionamiento-licencias.md)
- [x] A5. Estimación de condiciones técnicas (`8` parámetros): [`05-condiciones-tecnicas.md`](./05-condiciones-tecnicas.md)
- [x] A6. Estimación preliminar de condiciones económicas (hoja Excel con fórmulas + resumen): [`06-estimacion-condiciones-economicas.xlsx`](./06-estimacion-condiciones-economicas.xlsx) y [`06-estimacion-condiciones-economicas.md`](./06-estimacion-condiciones-economicas.md)

## 5. Autoevaluación de mínimos (marca solo lo que verificaste)

Los mínimos y las rúbricas están en `Rubricas_G3.md` (carpeta `03-support-material` de esta actividad).

| Mínimo | Mi conteo |
|---|---|
| [P1] Fichas diligenciadas / características medibles por ficha | `4` fichas (`2` SW + `2` HW) / `7 a 8` características medibles (`FT-SW-01: 8`, `FT-SW-02: 7`, `FT-HW-01: 8`, `FT-HW-02: 8`) |
| [P1] Referentes técnicos (`4` o más) / incluyen Ley 1581 de 2012, Ley 23 de 1982, Decisión Andina 351 y un estándar | `6` referentes legales + `3` estándares técnicos (`9` normas/estándares en `5` filas + `3` políticas internas separadas) / **sí** |
| [P1] Componentes de licencias / dependencias inventariadas | `9` componentes (`A4 §1`) / `16` (`12` npm + `4` motores base) (`A4 §2`) |
| Mis hojas de cálculo usan fórmulas | **sí** (`=SUM`, `=SUMIFS`, `=ROUND`, `=IF` verificadas con `0` errores de cálculo en Excel COM) |

## 6. Historial de trabajo

| Fecha | Qué hice ese día | Commits |
|---|---|---|
| `2026-11-30` | Construcción de plantilla propia de ficha técnica (`A1`) e investigación/redacción de referentes legales vigentes (`A3`) con validación en portales oficiales. | `a570516` |
| `2026-12-01` | Corrección visual de tabla en `A1` y desvinculación de carpeta ajena (`6ba7709`); elaboración de `A4` base con inventario npm y alertas `Redis` (`887a841`); al confirmarse `Variante C`, diseño y redacción de `A2`, actualización de `A3` y `A4`, `A5` y libro `A6` Excel/MD. | `6ba7709`, `887a841` |
| `2026-12-02` | Auditoría integral `G1`/`G2` ↔ `G3-P1`, commit de especificaciones `A1..A5` (`34b546e`), cierre financiero `A6` (`e3f24d9`) y saneamiento textual de celdas `.xlsx` + nota de trazabilidad `G1/G2 → G3`. | `34b546e`, `e3f24d9` |
| `2026-12-04` | Auditoría final E2E de coherencia contra `G1-P1/P2` y `G2-P1/P2`: precisión en `A5` (`RF-05` catálogo público y tabla `local_comercial`) y actualización de cierre en `README.md`. | *(listo para commit de cierre)* |

## 7. Fuentes consultadas

| Fuente (nombre y enlace) | Fecha de consulta | Para qué la usé |
|---|---|---|
| Función Pública — Ley 1581 de 2012: `https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981` | `2026-11-30` | Verificación arts. `17` y `26` (protección y transferencia de datos personales) en `A3`. |
| Función Pública / SUIN — Decreto 1074 de 2015: `https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=76608` | `2026-11-30` | Verificación arts. `2.2.2.25.5.1` y `2.2.2.25.5.2` (contrato de transmisión a nube) en `A3` y `A4`. |
| Función Pública — Ley 23 de 1982 (`art. 30`, `183`) y Ley 1450 de 2011 (`art. 28`): `https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=3431` / `?i=43101` | `2026-11-30` | Regulación derechos morales y cesión patrimonial en obras por encargo (`A3` y `A4 §3`). |
| OMPI / WIPO Lex — Decisión Andina 351 de 1993 (`https://www.wipo.int/wipolex/es/text/126136`) y DNDA (`https://www.derechodeautor.gov.co/`) | `2026-11-30` | Protección del soporte lógico desde creación (`arts. 23, 52`) y registro declarativo (`art. 53`). |
| Función Pública — Ley 1273 de 2009 (`?i=34492`) y Ley 527 de 1999 (`?i=4276`) | `2026-11-30` | Delitos informáticos (`269A–269J`) y validez jurídica de cupones/mensajes de datos. |
| ISO/IEC 25010 (`https://www.iso.org/standard/78176.html`), ISO/IEC 27001 (`https://www.iso.org/standard/82875.html`), W3C WCAG 2.2 (`https://www.w3.org/TR/WCAG22/`) | `2026-11-30` | Criterios medibles de calidad, seguridad y accesibilidad en `A1`, `A2` y `A3`. |
| Registro oficial npm (`https://registry.npmjs.org/`) | `2026-11-30` | Verificación de versiones exactas y licencias `MIT`/`Apache-2.0` de los `12` paquetes (`A4`). |
| Figma Pricing (`https://www.figma.com/pricing/`), GitHub Pricing (`https://github.com/pricing`), Resend (`https://resend.com/pricing`), Cloudflare Registrar (`https://www.cloudflare.com/products/registrar/`), DigitalOcean (`https://www.digitalocean.com/pricing`) | `2026-12-01` | Precios públicos comerciales reales sin licencias educativas para `A4` y `A6`. |

## 8. Uso de herramientas de IA (declaración)

| Herramienta | Para qué la usé | Qué parte del producto | Cómo verifiqué el resultado |
|---|---|---|---|
| **Antigravity (Asistente IA)** | Apoyo en redacción técnica estructurada, verificación de trazabilidad cruzada contra `G1`/`G2`, diseño de script generador `.xlsx` por automatización Excel COM y detección de alertas de licenciamiento. | Plantilla `A1`, fichas `A2`, tabla `A3`, matrices `A4/A5` y libro `A6`. | Consulté directamente los enlaces normativos oficiales y registros públicos (`npm`, proveedores cloud), ejecuté la apertura y recálculo completo en Excel COM verificando `0` errores y revisé línea por línea cada cifra y referencia frente a `G1`/`G2` y `Rubricas_G3.md`. |

## 9. Declaración de autoría

Declaro que este producto es de mi autoría, que lo elaboré reutilizando y ajustando el trabajo que realicé durante el año en mi fork, que las fuentes están citadas, que los usos de IA están declarados arriba y que puedo explicar cada decisión y cada cálculo en la verificación oral del sábado 5 de diciembre de 2026. Si trabajé con compañeros de equipo, lo indico aquí: **El análisis base del proyecto formativo Nuvora en `G1-P1` se originó en equipo de `3` aprendices del programa, pero todos los entregables, cálculos, variantes (`Variante C`), fichas y decisiones documentadas en esta carpeta `G3-P1-covaleda` fueron elaborados y sustentados de forma individual por `@covaleda402`.**

Declaro además que no incluí datos personales reales ni documentos reales de terceros en este repositorio público.

Usuario de GitHub: `@covaleda402` · Fecha: `2026-12-04`
