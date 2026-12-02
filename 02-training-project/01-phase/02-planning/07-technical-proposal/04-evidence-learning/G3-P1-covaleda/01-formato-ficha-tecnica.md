# A1 · Formato Propio de Ficha Técnica (Plantilla Nuvora)

**Proyecto Formativo:** Nuvora — Plataforma Transaccional Gastronómica (Caso: Centro Comercial San Pedro Plaza, Neiva)  
**Programa:** Tecnología en Análisis y Desarrollo de Software (ADSO) · Ficha `3413974`  
**Autor:** `@covaleda402`  
**Actividad:** Guía 3 · Producto 1 (`G3-P1-covaleda`) · Competencia `220501094` (RAP `593060`)  
**Variante Asignada / Aplicada:** **Variante C** *(elegida según autorización del instructor: `250` usuarios totales, `60` concurrentes pico, `3` zonas/sedes operativas, `99,5 %` disponibilidad mensual, tope Año 1 `$110.000.000 COP`)*  
**Fecha de actualización:** `2026-12-01` · **Versión:** `1.0`

---

## 1. Estándar de Referencia e Instrucciones de Diligenciamiento

Este formato propio de ficha técnica toma como base metodológica los lineamientos de especificación verificable de **ISO/IEC/IEEE 29148** (requisitos y atributos verificables sin ambigüedad) y el modelo de calidad de producto **ISO/IEC 25010** (métricas de rendimiento, seguridad, fiabilidad, compatibilidad, usabilidad y mantenibilidad).

### Reglas de uso obligatorio en todas las fichas de `A2`
1. **Neutralidad tecnológica:** No se exige marca ni modelo comercial como requisito en ninguna ficha, salvo compatibilidad técnica indispensable debidamente justificada en el Campo 08.
2. **Características estrictamente medibles:** Cada fila del Campo 07 debe declarar obligatoriamente **Parámetro técnico**, **Valor mínimo o rango exigido**, **Unidad de medida** y **Método de verificación objetivo** (se prohíben adjetivos vagos como *"rápido"*, *"potente"*, *"amplio"* o *"suficiente"*).
3. **Coherencia con la variante del Anexo A y G2:** Todas las cantidades, capacidades y métricas de disponibilidad/rendimiento deben trazarse a la **Variante C (Anexo A)** y a los nodos/componentes definidos en la entrega `G2-P1-covaleda` (`04-arquitectura-software`, `05-vista-componentes`, `06-vista-despliegue`).
4. **Uso uniforme:** Toda ficha diligenciada en [`02-fichas-tecnicas-diligenciadas.md`](./02-fichas-tecnicas-diligenciadas.md) reproduce los **14 campos** de esta plantilla sin omitir ni renombrar secciones.

---

## 2. Estructura del Formato Estándar de Ficha Técnica (`14 Campos`)

| N.º | Campo de la Ficha | Tipo de Dato / Requisito de Diligenciamiento | Obligatorio |
| :---: |---|---| :---: |
| **01** | **Código de Identificación** | Código único consecutivo (`FT-SW-01`, `FT-SW-02`, `FT-HW-01`, `FT-HW-02`, ...) | Sí |
| **02** | **Categoría y Tipo de Ítem** | Clasificación: *Software propio*, *Software / Servicio en la nube (SaaS/PaaS)* o *Hardware / Infraestructura (IaaS / Equipo)* | Sí |
| **03** | **Nombre Genérico del Bien o Servicio** | Denominación técnica neutral sin marcas ni modelos comerciales | Sí |
| **04** | **Descripción Técnica y Función en Nuvora** | Propósito funcional/operativo, alcance dentro del sistema y módulo o nodo de G2 al que pertenece | Sí |
| **05** | **Cantidad y Unidad de Medida** | Valor numérico exacto, unidad (`instancias`, `licencias`, `unidades`, `nodos`, `cuentas`) y fórmula/supuesto desde la variante del Anexo A | Sí |
| **06** | **Referente de Origen y Trazabilidad G1/G2** | Requisitos (`RF`/`RNF`), reglas de negocio (`RN`) o componentes/nodos de arquitectura que fundamentan la ficha | Sí |
| **07** | **Características Técnicas Medibles** | Tabla con mínimo **6 filas**: `Parámetro` \| `Valor requerido` \| `Unidad` \| `Método de verificación` | Sí |
| **08** | **Compatibilidad e Interoperabilidad** | Protocolos, interfaces, APIs, versiones mínimas o restricciones técnicas (único lugar donde se justifica compatibilidad si aplica) | Sí |
| **09** | **Normas Legales y Estándares Aplicables** | Leyes colombianas (`Ley 1581/2012`, `Decreto 1074/2015`, `Ley 23/1982`, etc.) y estándares (`ISO/IEC 25010`, `27001`, `WCAG 2.2`, `TLS 1.3`) | Sí |
| **10** | **Seguridad y Tratamiento de Datos** | Controles de autenticación, cifrado en tránsito/reposo, respaldos, aislamiento de red o mención de no tratamiento | Sí |
| **11** | **Modelo de Licenciamiento / Acceso** | Propietario, suscripción, código abierto (MIT/Apache/PostgreSQL/BSD) o servicio administrado y obligaciones de cumplimiento | Sí |
| **12** | **Garantía, Soporte y ANS Esperado** | Tiempo mínimo de garantía o continuidad, disponibilidad mensual objetivo (según G2 y variante del Anexo A), RTO/RPO y tiempos de atención | Sí |
| **13** | **Criterios de Aceptación y Prueba de Recepción** | Protocolo concreto que ejecutará el equipo para aprobar la entrega o recepción técnica del bien/servicio | Sí |
| **14** | **Observaciones, Supuestos y Control de Versión** | Supuestos de variante, exclusiones explícitas, fecha, versión (`v1.0`) y responsable (`@covaleda402`) | Sí |

---

## 3. Plantilla Base Lista para Diligenciar

### Ficha Técnica `[FT-XX-NN]` — `[Nombre Genérico sin Marca]`

| N.º | Campo | Contenido Diligenciado |
| :---: |---|---|---|
| **01** | **Código de Identificación** | `FT-XX-NN` |
| **02** | **Categoría y Tipo de Ítem** | `[Software propio / Servicio cloud / Hardware o Infraestructura]` |
| **03** | **Nombre Genérico del Bien o Servicio** | `[Nombre técnico neutral sin marca]` |
| **04** | **Descripción Técnica y Función en Nuvora** | `[Descripción objetiva y rol dentro del sistema]` |
| **05** | **Cantidad y Unidad de Medida** | `[N]` `[unidad]` *(cálculo desde variante del Anexo A: ...)* |
| **06** | **Referente de Origen y Trazabilidad G1/G2** | `[RF / RNF / Nodo / Componente]` |
| **07** | **Características Técnicas Medibles** | *(Diligenciar en la tabla del Campo 07 a continuación — mínimo 6 filas)* |
| **08** | **Compatibilidad e Interoperabilidad** | `[Protocolos, APIs, puertos, estándares de interfaz]` |
| **09** | **Normas Legales y Estándares Aplicables** | `[Normas y estándares aplicables al ítem]` |
| **10** | **Seguridad y Tratamiento de Datos** | `[Controles CID / Ley 1581 / cifrado]` |
| **11** | **Modelo de Licenciamiento / Acceso** | `[Tipo de licencia / suscripción / obligaciones]` |
| **12** | **Garantía, Soporte y ANS Esperado** | `[Garantía, disponibilidad, ventana de soporte, RTO/RPO]` |
| **13** | **Criterios de Aceptación y Prueba de Recepción** | `[Evidencias y pruebas objetivas al recibir]` |
| **14** | **Observaciones, Supuestos y Control de Versión** | `v1.0` · Fecha `AAAA-MM-DD` · Autor `@covaleda402` · `[Supuestos]` |

#### Campo 07 · Características Técnicas Medibles (Mínimo 6)

|  #  | Parámetro Técnico                | Valor Mínimo / Requerido | Unidad de Medida | Método de Verificación Objetivo              |
| :-: | -------------------------------- | ------------------------ | ---------------- | -------------------------------------------- |
|  1  | `[Parámetro medible 1]`          | `[Valor / rango]`        | `[Unidad]`       | `[Herramienta, comando o prueba objetiva 1]` |
|  2  | `[Parámetro medible 2]`          | `[Valor / rango]`        | `[Unidad]`       | `[Herramienta, comando o prueba objetiva 2]` |
|  3  | `[Parámetro medible 3]`          | `[Valor / rango]`        | `[Unidad]`       | `[Herramienta, comando o prueba objetiva 3]` |
|  4  | `[Parámetro medible 4]`          | `[Valor / rango]`        | `[Unidad]`       | `[Herramienta, comando o prueba objetiva 4]` |
|  5  | `[Parámetro medible 5]`          | `[Valor / rango]`        | `[Unidad]`       | `[Herramienta, comando o prueba objetiva 5]` |
|  6  | `[Parámetro medible 6]`          | `[Valor / rango]`        | `[Unidad]`       | `[Herramienta, comando o prueba objetiva 6]` |
