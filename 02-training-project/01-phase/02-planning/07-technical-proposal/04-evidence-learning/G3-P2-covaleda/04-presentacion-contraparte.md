# B4 · Presentación y Guion de Negociación con la Contraparte (`Variante C`)

**Proyecto Formativo:** Nuvora — Plataforma Transaccional Gastronómica (Caso: C.C. San Pedro Plaza, Neiva)  
**Programa:** Tecnología en Análisis y Desarrollo de Software (ADSO) · Ficha `3413974`  
**Autor / Proponente:** `@covaleda402`  
**Actividad:** Guía 3 · Producto 2 (`G3-P2-covaleda`) · Competencia `220501094` (RAP `593061` · Criterio `C4`)  
**Formato:** `10` Diapositivas estructuradas + Guion cronometrado de **`10` minutos** (`8–12` exigidas) · **Fecha:** `2026-12-01`

---

## 1. Estrategia y Propósito de la Negociación (Declaración Previa)

*(Preparación basada en negociación por intereses de Fisher, Ury y Patton — Guía 3 §6)*:

| Elemento Obligatorio (`C4`) | Declaración Específica para la Sesión con Contraparte (`Nuvora v1.0`) |
|---|---|
| **Objetivo de la Negociación** | Obtener validación técnica y comercial de la **Propuesta Nuvora `v1.0`** (`Variante C`: `250` usuarios, `60` concurrentes, `3` zonas, `99,5 %` mensual) definiendo acuerdos verificables de ajuste (`v1.1`) para viabilizar el contrato (`12` semanas / `60` días hábiles). |
| **Posición Ideal (Meta Completa)** | Aprobar el alcance integral (`20` RF / `10` tablas `3FN` / `DigitalOcean NYC`), precio de venta Año 1 **`$ 81.939.949 COP` (IVA `19 %` incluido, con margen `20 % s/precio`)**, hitos de pago `30 % / 40 % / 30 %`, `RTO <= 4 h`, `RPO <= 24 h` y disponibilidad **`>= 99,5 %`** sin cambios de arquitectura base. |
| **Posición Mínima Aceptable (Piso)** | Conceder facilidades comerciales puntuales **(a)** dividir el pago de la operación recurrente post-salida en cuotas mensuales iguales (`$1,99M/mes` oper. rec. c/margen e IVA) en lugar de anticipo anual, **(b)** reducir margen comercial hasta un piso del **`15 % s/precio`** (**`$ 77.120.000 COP` Año 1 c/IVA** aprox.) o ajustar horarios del ANS/reporte, **manteniendo intocables** el bloqueo `SELECT...FOR UPDATE`, `Ley 1581/2012`, respaldos diarios S3 `AES-256` y la instancia Staging para `POL-DIS-02`. |
| **MAAN / BATNA** *(Mejor Alternativa a un Acuerdo Negociado)* | Si la contraparte exige rebajas por debajo de costos base (`< $65,5M` c/IVA) o incluir pasarelas PSE y logística de domicilios sin adición de presupuesto/plazo: **retirar la oferta llave en mano** y proponer una **Fase 0 / Piloto mínimo de catálogo unizona** fuera de contrato anual (`~4 semanas`), o reasignar el equipo ADSO hacia comercios ancla independientes que respeten el margen técnico mínimo. |

---

## 2. Guion Cronometrado (`10` Diapositivas · `10:00` Minutos) en Orden de Interés del Cliente

> **Secuencia estricta (`C4`):** *Problema → Beneficio → Solución → Costo → Plazo → Riesgos → Siguientes pasos*.

### Diapositiva 1 · Portada y Propósito de Sesión (`0:00 – 0:30`)
- **Contenido visual:** **Nuvora (`v1.0`)** · Digitalización promocional segura para las `3` zonas gastronómicas de San Pedro Plaza · `@covaleda402` · `Variante C` (`250` usuarios / `60` concurrentes / `99,5 %`).
- **Guion oral:** Saludo y encuadre ejecutivo: en los próximos 10 minutos revisaremos el problema operativo actual de la plazoleta, el impacto medible que aporta Nuvora, la arquitectura sin compra de hardware, el presupuesto bajo el tope de `$110M`, los riesgos cubiertos y los pasos para cerrar ajustes hacia la versión contractual `v1.1`.

### Diapositiva 2 · 1) El Problema de Negocio en San Pedro Plaza (`0:30 – 1:40`)
- **Contenido visual:** `3` dolores reales: **(1)** Promociones sin trazabilidad real de redención; **(2)** Fraude por duplicación de capturas QR en cajas simultáneas; **(3)** Costos prohibitivos de hardware POS propietario en `3` zonas.
- **Guion oral:** Actualmente los restaurantes promocionan combos sin saber qué visitante redime realmente ni impedir que un cupón se use dos veces al mismo tiempo en cajas distintas (`RN-04`). Además, los comercios rechazan soluciones que los obliguen a comprar datáfonos o tabletas costosas.

### Diapositiva 3 · 2) Beneficio Directo para Administración y Locatarios (`1:40 – 2:50`)
- **Contenido visual:** Indicadores clave de valor: **`$0` inversión en hardware POS cliente**, control antifraude `0` dobles canjes, **validación `< 1,5 s` en hora pico (`60` concurrentes)**, analítica por las `3` zonas y cumplimiento total `Ley 1581/2012`.
- **Guion oral:** Antes de hablar de código, veamos qué gana el centro comercial: tráfico presencial medible por zona, eliminación del fraude en caja sin adquirir un solo equipo nuevo, y protección legal desde el registro (`opt-in` Ley 1581) y de propiedad intelectual ante la DNDA.

### Diapositiva 4 · 3) Solución Funcional: PWA Visitante + Terminal POS (`2:50 – 4:00`)
- **Contenido visual:** Flujo de extremo a extremo (`M-01`, `M-02`, `M-03`): Catálogo anónimo ultrarrápido → Registro opt-in → Generación cupón QR `HMAC-SHA256` (`120 min`) → Validación óptica o **respaldo alfanumérico de `8` caracteres** (`RNF-08`).
- **Guion oral:** Para el comensal es una PWA sin instalación (`360–430 px`, accesibilidad `WCAG 2.2 AA`). Para el cajero (`rol LOCATARIO`), funciona en cualquier navegador con cámara o digitando el código corto `8` caracteres si falla la cámara o la luz del mostrador, siempre con datos PII del cliente enmascarados.

### Diapositiva 5 · 3b) Arquitectura Limpia y Despliegue Cloud sin Marcas Atadas (`4:00 – 5:10`)
- **Contenido visual:** Diagrama ajustado `B3` (`4` nodos: `Clientes 3 zonas` → `DigitalOcean Prod VPS 4vCPU/8GB [Nginx + NestJS + Valkey/Redis BSD-3]` → `Managed PostgreSQL 15+ VPC + Spaces S3 250 GiB` + `Staging QA` + `SaaS Resend/DNS/GitHub`).
- **Guion oral:** La arquitectura separa presentación, aplicación, dominio e infraestructura (`4` capas limpias) y utiliza **DigitalOcean (`NYC`)**, elegida frente a AWS y Vultr en nuestro comparativo porque ahorra **`$1.065.600 COP` en TCO a 36 meses**, mantiene la base de datos aislada en red privada sin puertos públicos y evita riesgos legales de licencias `GPL/AGPL` fijando `Redis <= 7.2.4 / Valkey (BSD-3)`.

### Diapositiva 6 · 4) Estructura de Costos, Margen y Tope Presupuestal (`5:10 – 6:30`)
- **Contenido visual:** Tabla resumen **`B2`** vs Tope Variante C (`$110.000.000`):
  - Subtotal Costos Año 1 (`SW + HW`): **`$ 50.515.680 COP`** (`86 %` SW / `14 %` HW)
  - Contingencia (`R1..R5` de matriz de riesgos): **`$ 4.570.000 COP`** (`9,05 %`)
  - Precio Oferta Antes de IVA (`Margen 20 % s/Precio`): **`$ 68.857.100 COP`**
  - IVA `19 %` (al final tras contingencia): **`$ 13.082.849 COP`**
  - **TOTAL CLIENTE AÑO 1 (IVA INCLUIDO):** **`$ 81.939.949 COP`** (**`25,5 %` abajo del tope `$110M`**, holgura `$28.060.051`) · Proyección `36 m`: `$133.409.473 c/IVA`.
- **Guion oral:** Cada peso está trazado a los módulos (`695 h`) y nodos del diagrama. Incluyendo margen comercial del `20 % sobre precio`, reserva real de riesgos e IVA `19 %` al final, el primer año completo queda en **`$81.939.949 COP`**, dejando más de `$28` millones por debajo del techo presupuestal del centro comercial.

### Diapositiva 7 · 5) Plazo de Ejecución, Hitos y Ruta Crítica (`6:30 – 7:30`)
- **Contenido visual:** Cronograma **SCRUM (`12` semanas = `60` días hábiles)** · EDT `12` tareas · Ruta crítica calculada **`T1→T2→T5→T6→T7→T9→T10→T11→T12` (`H = 0`)** · Hitos de pago: **`30 %` (Día 18)**, **`40 %` (Día 44 Staging)**, **`30 %` (Día 60 Go-Live)**.
- **Guion oral:** Entregamos el sistema operativo en **`12` semanas (`60` días hábiles)**. El cliente nunca paga por el paso del tiempo, sino por hitos técnicos verificados en ambiente real hasta la capacitación de locatarios (`3` zonas) y el simulacro de respaldo `RTO <= 4 h`.

### Diapositiva 8 · 6) Gestión de Riesgos, Garantías y ANS (`7:30 – 8:30`)
- **Contenido visual:** Top riesgos cubiertos (`$4.570.000` en `R1..R5`: concurrencia/cámaras, TRM `$4.000`, picos `> 60`, auditoría `Ley 1581/WCAG`, SMTP) + **Garantía `90` días** + **`ANS`**: **`>= 99,5 %`** (`<= 216 min` / `3,6 h/mes`), `p95 <= 1,5 s`, S1 `<= 1 h`, **`RPO <= 24 h / RTO <= 4 h`** con créditos automáticos (`2 %–5 %`).
- **Guion oral:** En lugar de inventar un colchón arbitrario, la contingencia de `$4.570.000` corresponde exactamente al valor esperado de los 5 riesgos financieros reales; además respaldamos la operación con créditos explícitos en el ANS y simulacro mensual de recuperación.

### Diapositiva 9 · 7) Siguientes Pasos hacia Propuesta `v1.1` y Contrato (`8:30 – 9:15`)
- **Contenido visual:** Hoja de ruta post-reunión: `(1)` Registro de observaciones en el **Acta de Validación (`B5`)** y confirmación escrita de contraparte; `(2)` Ajuste técnico/económico de parámetros en **`v1.1` (`B7`)**, presupuesto e `ANS` (`B6`); `(3)` Cierre de términos de referencia (`ToR`) y firma contractual.
- **Guion oral:** Hoy recogemos sus requerimientos de ajuste u objeciones, clasificamos cuáles entran por viabilidad técnica/presupuestal y cuáles deben descartarse para proteger la estabilidad del sistema, dejando emitida la versión `v1.1` lista para contratación.

### Diapositiva 10 · Matriz de Objeciones Anticipadas y Respuestas Basadas en Datos (`9:15 – 10:00`)

| # | Objeción Anticipada de la Contraparte | Respuesta Preparada con Datos Verificables (`P1 / B1 / B2 / B3`) |
| :---: |---|---|
| **1** | **«¿Por qué no incluyen pagos en línea (PSE/Nequi) y módulo de domicilios por el mismo valor?»** | Integrar pasarelas PCI/PSE y logística externa exige cumplimiento normativo adicional, conciliación bancaria y `+6–8` semanas de desarrollo (`~+$15M–$20M`), rompiendo el plazo de `12` semanas y el alcance MVP (`E1`). Sin embargo, la arquitectura `4 capas` deja las interfaces aisladas para habilitarlo como **Fase 2** tras validar retorno de cupones. |
| **2** | **«¿Por qué pagar `VPS Staging` (`$96.000/m`) y herramientas comerciales (`Figma/GitHub/Resend`) si existen cuentas gratis?»** | Las cuentas educativas o gratuitas prohíben explotación comercial o imponen topes críticos (ej. Resend Free bloquea al correo `101`/día en campañas de `250` usuarios). Además, sin `VPS Staging` (`POL-DIS-02`), probar carga a `60` concurrentes o simular restauración de S3 (`RTO <= 4 h`) degradaría Producción por debajo de la meta contractual del **`99,5 %`**. |
| **3** | **«¿Los locatarios en las `3` zonas tendrán que comprar tabletas o lectores QR nuevos?»** | **No (`$0` CAPEX cliente — `EXC-01`).** Tanto la PWA móvil como el Terminal POS corren en cualquier navegador moderno sobre computadores/celulares existentes (`FT-SW-01`), e incorporan código manual corto de **`8` caracteres (`RNF-08`)** si un local no tiene cámara o escáner USB. |
| **4** | **«¿Podemos bajar la disponibilidad contractual o pagar todo a la entrega final (`0 %` anticipo)?»** | Podemos flexibilizar hitos intermedios o facturar la operación recurrente mes vencido post-lanzamiento (Posición Mínima); sin embargo, reducir el `SLA` por debajo de `99,5 %` afecta la operación en fines de semana pico, y trabajar `12` semanas con `0 %` de capital de hitos trasladaría todo el riesgo financiero (`M1..M10` = `$29,9M`), obligando a activar pagos por hitos verificados (`30/40/30` o `25/35/25/15`). |
