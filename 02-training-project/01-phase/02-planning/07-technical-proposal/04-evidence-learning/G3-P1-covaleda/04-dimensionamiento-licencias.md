# A4 · Dimensionamiento de Licencias, Inventario de Dependencias y Licencia Propia de Nuvora

**Proyecto Formativo:** Nuvora — Plataforma Transaccional Gastronómica (Caso: Centro Comercial San Pedro Plaza, Neiva)  
**Programa:** Tecnología en Análisis y Desarrollo de Software (ADSO) · Ficha `3413974`  
**Autor:** `@covaleda402`  
**Actividad:** Guía 3 · Producto 1 (`G3-P1-covaleda`) · Competencia `220501094` (RAP `593060` · Criterio `C4`)  
**Variante Aplicada:** **Variante C** (`250` usuarios totales, `60` concurrentes en pico, `3` zonas/sedes operativas en San Pedro Plaza, `99,5 %` disponibilidad mensual, tope Año 1 `$110.000.000 COP`, TRM referencia `$4.000 COP/USD`, valores sin IVA)  
**Fecha de actualización:** `2026-12-01` *(fuentes y versiones verificadas `2026-11-30` / `2026-12-01`)*

---

## 1. Matriz de Componentes Tecnológicos del Stack Nuvora (Basada en G2 y Variante C)

Los componentes corresponden exactamente al stack definido en [`G2-P1-covaleda/01-ficha-interpretacion-plataforma.md`](../../../06-architecture/04-evidence-learning/G2-P1-covaleda/01-ficha-interpretacion-plataforma.md), [`G2-P1-covaleda/06-vista-despliegue.md`](../../../06-architecture/04-evidence-learning/G2-P1-covaleda/06-vista-despliegue.md) y las fichas `A2`. Se cubren **9 componentes** (`>= 6` exigidos por `Rubricas_G3.md`).

> **Variables de parametrización de la Variante C (Anexo A):**  
> `U_tot = 250` usuarios totales (`75` operativos en `3` zonas + `175` visitantes piloto) · `U_conc = 60` concurrentes pico · `Sedes = 3` zonas · `Disp = 99,5 % mensual` (`<= 216 min/mes`) · `N_dev = 3` integrantes del equipo (`G1-P1`) · `TRM = $4.000 COP/USD`.

| # | Categoría (`C4`) | Componente en **Nuvora (`G2` / `A2`)** | Tipo de Licencia | Modelo de Cobro | Fórmula de Cantidad desde Variante C | Costo y Periodicidad (`COP`, sin IVA) | Obligación de Cumplimiento |
| :---: |---|---|---|---|---|---|---|
| **1** | **Sistema Operativo Servidor** | **Ubuntu Server LTS (22.04 / 24.04)** en servidores VPS (`FT-HW-01`) | Software Libre / Código Abierto mixto (núcleo Linux `GPL-2.0` + paquetes `MIT/Apache/GPL`) | **Gratuita** en uso comunitario estándar *(incluida en VPS sin recargo OS)* | `N_vps = 1 (Prod) + 1 (Staging para POL-DIS-02)` dado `Disp = 99,5 % <= 99,5 %` y `U_conc = 60` = **`2` nodos Linux** | **`$0` por licencia OS** *(el cómputo IaaS se refleja en fila 7)* | Conservar avisos GPL/Apache de paquetes base; sin regalías ni cobro por núcleo en ejecución cloud privada/VPS. |
| **2** | **Base de Datos Relacional** | **PostgreSQL 15+** *(10 tablas / 64 col. 3FN + `pgcrypto`, `FT-HW-02`)* | **PostgreSQL License** *(código abierto permisivo OSI)* | **Gratuita** por instancia/núcleo *(motor OS `$0`; servicio DBaaS VPC en fila 7)* | `1` clúster principal (`Disp = 99,5 %` no exige réplica standby multi-región obligatoria de `99,9 %`); `max_connections >= 97 > U_conc (60)` = **`1` instancia** | **`$0` por licencia de motor** *(servicio administrado VPC costeado en fila 7)* | Mantener aviso de copyright y exención de garantía en documentación/distribución; uso comercial irrestricto sin copyleft. |
| **3** | **Caché en Memoria** | **Redis 7.2.4 / Valkey** en contenedor Docker (`Nodo 2` de `FT-HW-01`) | **BSD-3-Clause** *(solo hasta Redis `7.2.4` o fork **Valkey**; ver Alerta #1)* | **Gratuita** por instancia dentro del contenedor VPS | `1` instancia compartida para las `3` zonas; RAM asignada `512 MB` sobre `8 GB` de Prod (`~60 concurrentes × ~1 MB catálogo/sesión + margen`) = **`1` instancia** | **`$0` por licencia** | Conservar aviso de copyright BSD-3; **prohibido actualizar a Redis >= 7.4 (`RSALv2/SSPLv1`) o 8 (`AGPLv3`)** sin análisis previo. |
| **4** | **Lenguaje, Runtime y Framework** | **Node.js 20+ LTS** (`MIT`), **TypeScript 7.0** (`Apache-2.0`), **NestJS 12.6** (`MIT`) y **React PWA 19.3** (`MIT`) | Código Abierto Permisivo (`MIT` y `Apache-2.0`) | **Gratuita** *(sin costo por usuario ni por núcleo)* | `1` base de código unificada atendiendo `U_tot = 250`, `U_conc = 60` y `Sedes = 3` zonas | **`$0` por licencia** *(horas de ingeniería presupuestadas en `A6` y `B2`)* | Incluir avisos de copyright y licencias `MIT` + archivo `NOTICE`/`Apache-2.0` en `THIRD_PARTY_NOTICES.md`. |
| **5** | **Librerías Clave de Aplicación** | `typeorm`, `pg`, `bcrypt`, `jsonwebtoken`, `@nestjs/jwt`, `qrcode`, `html5-qrcode`, `ioredis`, `class-validator` (`12` npm) | Código Abierto Permisivo (`MIT` y `Apache-2.0`) | **Gratuita** sin regalías ni tope de usuarios | `1` árbol versionado (`package-lock.json`) replicado en Prod y Staging para `250` usuarios | **`$0` por licencia de dependencia** | Conservar avisos `MIT` / `Apache-2.0`; auditoría `license-checker` en CI antes de cada release para bloquear `GPL/AGPL`. |
| **6** | **Herramientas de Desarrollo y Diseño** | **VS Code** (`MIT`), **Docker Engine** (`Apache-2.0` en VPS/CI) + **Figma Professional** (diseño UX/UI `M-01..M-03`) | Mixto: Libre/Gratuito (`VS Code`, `Docker Engine`) + **Suscripción comercial por usuario nominal** (`Figma Pro`) | **Nominal por asiento mensual** (`USD $20,00/mes` Figma Pro durante `3` meses de construcción) | `1` asiento nominal UX/UI (`N_dev = 3`, `1` rol de diseño) × `3 meses` de proyecto; `3` entornos IDE gratuitos; reemplaza uso educativo | **`$240.000 COP` único** (`1 × $20 × 3 m × $4.000`) | **Prohibido usar licencia educativa** en oferta comercial; cumplir tope comercial Docker (`< 250 emp. / < USD 10M`) o usar `Podman/Docker Engine`. |
| **7** | **Hosting Cloud, DBaaS VPC y Backups S3** | **VPS Prod + Staging (`FT-HW-01`)**, **PostgreSQL VPC + Spaces S3 250 GB (`FT-HW-02`)**, **Nginx** (`BSD-2`) y **TLS 1.3** (`Let's Encrypt`) | **Suscripción Cloud IaaS/DBaaS** mensual + software proxy `BSD-2-Clause` (`$0`) + ACME gratuito | **Suscripción mensual por capacidad** (`vCPU/RAM/GB`) según `U_conc = 60` y `Disp = 99,5 %` | `1` VPS Prod `4vCPU/8GB` + backup semanal (`$57,60 USD/mes`) + `1` VPS Staging `2vCPU/4GB` (`$24 USD/mes`) + `1` DBaaS `2vCPU/4GB` (`$60,90 USD/mes`) + S3 `250GB` (`$5 USD/mes`) = **`USD $147,50/mes`** | **`$590.000 COP/mes`** (`$7.080.000 COP/año` · `$21.240.000 COP / 36 m`, recurrente cloud) | Suscribir **Contrato de Transmisión de Datos (`Decreto 1074/2015 art. 2.2.2.25.5.2`)** con el proveedor cloud; renovar TLS Let's Encrypt cada `<= 60` días. |
| **8** | **Control de Versiones y CI/CD** | **Git** (`GPL-2.0` CLI) + **GitHub Team** (repositorio privado + Actions CI/CD) | CLI `GPL-2.0` *(no contagia código alojado)* + **Suscripción SaaS comercial** | **Por usuario nominal** (`USD $4,00/usuario/mes`) | `N_dev = 3` desarrolladores (`G1-P1`) × `USD $4,00/mes × 12 meses × $4.000` = **`3` asientos nominales** | **`$48.000 COP/mes`** (`$576.000 COP/año` · `$1.728.000 COP / 36 m`, recurrente anual) | Mantener código propietario en repositorio privado separado del portafolio académico público; prohibido exponer `.env` o llaves `HMAC`. |
| **9** | **Mensajería Transaccional y DNS (`FT-SW-02`)** | **Correo Transaccional SaaS (`Resend Pro`)** + **Dominio público `.com` (`Cloudflare Registrar`)** | **Suscripción SaaS comercial** (`API/SMTP` + registrador DNSSEC) | **Suscripción mensual** (correo `50.000/mes` sin tope diario) + **Anual** (dominio `.com`) | `1` cuenta Pro (`$20 USD/mes`) cubriendo `U_tot = 250` + ráfagas en `3` zonas sin bloqueo de `100/día`; `1` dominio `.com` (`$11,17 USD/año`) | **Correo:** `$960.000 COP/año` (`$80.000/mes`) · **Dominio:** `$44.680 COP/año` *(Total `FT-SW-02`: **`$1.004.680 COP/año`** / **`$3.014.040 COP / 36 m`**)* | Configurar `SPF`, `DKIM` y `DMARC` al 100 %; suscribir cláusula de Encargado/Transmisión (`Ley 1581/2012`) por tránsito de correos `RF-03`. |

### Resumen Financiero de Licencias y Servicios Cloud (Sin IVA · TRM `$4.000`)

| Rubro Consolidado | Periodicidad | Mes (`COP`) | Año 1 (`12 m`) | Horizonte `36 m` | Destino en `A6` y `B2` |
|---|---|---:|---:|---:|---|
| **Licencias de Software y SaaS** *(Figma Pro único + GitHub Team + Resend Pro + Dominio `.com`)* | Único (`$240.000`) + Recurrente (`$1.580.680/año`) | `$131.723` *(rec. prom.)* | **`$1.820.680`** | **`$4.982.040`** | Categoría **Licencias / SaaS (`Software`)** |
| **Infraestructura Cloud IaaS / DBaaS / S3** *(`FT-HW-01` + `FT-HW-02`: Prod, Staging, Postgres VPC, Spaces S3)* | Recurrente mensual (`USD $147,50/mes`) | `$590.000` | **`$7.080.000`** | **`$21.240.000`** | Categoría **Hardware / Infraestructura Cloud** |
| **Total Licencias SaaS + Infraestructura Cloud** | Mixto | — | **`$8.900.680`** | **`$26.222.040`** | Coherente 100 % con `A6` y `B2` |

> **Nota sobre costo de reemplazo de componentes (`Anexo D`):** Si en el futuro fuera necesario reemplazar una librería crítica (ej. migrar de `html5-qrcode` a otro motor escáner o sustituir Redis por Valkey en configuración), el costo de adaptación se calcula como `horas de refactorización × tarifa/hora` (`ej. 8 h × $45.000 = $360.000 COP`) y se incorpora dentro de la estimación económica junto a las licencias (`A6`). Para `Valkey`, al ser reemplazo *drop-in* binario compatible con `ioredis`, el cambio tiene costo `$0` en licencia y `<= 2 h` (`$90.000`) de validación CI.

---

## 2. Inventario Verificado de Dependencias de Código y Alertas de Compatibilidad

El inventario se verificó directamente el **`2026-11-30`** contra el registro oficial de paquetes **`registry.npmjs.org`** y documentación oficial de los motores arquitectónicos declarados en `G2-P1` y `G2-P2`. Se listan **12 dependencias npm + 4 componentes base** (`>= 5` exigidos).

| # | Paquete / Componente | Rol en **Nuvora (G1/G2)** | Versión Verificada (`2026-11-30`) | Licencia Exacta | Compatible con Software Comercial Propietario | Obligación Principal |
| :---: |---|---|---|---| :---: |---|
| **1** | `@nestjs/core` | Framework modular Backend API REST/WebSockets (`4 capas`) | `12.6.3` | **MIT** | Sí | Conservar aviso de copyright y licencia MIT. |
| **2** | `@nestjs/jwt` | Emisión y verificación de tokens de sesión (`RF-02`) | `12.0.5` | **MIT** | Sí | Conservar aviso de copyright y licencia MIT. |
| **3** | `typescript` | Lenguaje tipado estático Full-Stack (`G2-P1 §4.1`) | `7.0.2` | **Apache-2.0** | Sí | Conservar licencia, aviso `NOTICE` y declarar cambios si se modifica el compilador. |
| **4** | `react` | Interfaz PWA Visitante, Portal Admin y Terminal POS (`M-01..M-03`) | `19.3.1` | **MIT** | Sí | Conservar aviso de copyright y licencia MIT. |
| **5** | `typeorm` | Capa de infraestructura ORM y transacciones ACID (`SELECT ... FOR UPDATE`) | `1.1.3` | **MIT** | Sí | Conservar aviso de copyright y licencia MIT. |
| **6** | `pg` | Driver nativo de conexión TLS/SSL hacia PostgreSQL 15+ | `8.23.1` | **MIT** | Sí | Conservar aviso de copyright y licencia MIT. |
| **7** | `bcrypt` | Dispersión irreversible de contraseñas con sal, costo >= 12 (`RNF-02`) | `6.0.0` | **MIT** | Sí | Conservar aviso de copyright MIT (nota: depende en compilación de binarios C++/OpenSSL del entorno Node). |
| **8** | `jsonwebtoken` | Firma y validación criptográfica de tokens JWT | `9.0.3` | **MIT** | Sí | Conservar aviso de copyright y licencia MIT. |
| **9** | `qrcode` | Generación dinámica de matriz QR en billetera móvil (`RF-14`) | `1.5.4` | **MIT** | Sí | Conservar aviso de copyright y licencia MIT. |
| **10** | `html5-qrcode` | Lector óptico de código QR por cámara en terminal POS (`RF-16`) | `2.3.8` | **Apache-2.0** | Sí | Incluir copia de licencia Apache-2.0 y atribuciones en `THIRD_PARTY_NOTICES.md`; otorga licencia explícita de patentes. |
| **11** | `ioredis` | Cliente Redis desde NestJS (`ComponenteCatalogo` y `ComponentePromociones`) | `6.1.0` | **MIT** | Sí | Conservar aviso de copyright y licencia MIT. |
| **12** | `class-validator` | Pipes de validación estricta en controladores contra over-posting/inyección | `0.15.1` | **MIT** | Sí | Conservar aviso de copyright y licencia MIT. |
| **13** | **PostgreSQL 15+** *(Motor BD)* | Persistencia 3FN (`10` tablas / `64` columnas) y extensión `pgcrypto` | `15+` | **PostgreSQL License** | Sí | Conservar texto de copyright; uso comercial irrestricto sin regalías. |
| **14** | **Redis 7.0** *(o **Valkey**)* | Caché en memoria (`< 5 ms` para catálogo y franjas en hora pico) | `7.0.x` / `7.2.4` | **BSD-3-Clause** *(¡ver Alerta #1!)* | **Condicionada a versión <= 7.2.4 o Valkey** | Conservar aviso BSD-3; **NO usar imagen `latest` (>= 7.4 / 8.0)** sin evaluar cambio de licencia. |
| **15** | **Nginx** | Proxy inverso, terminación `TLS 1.3` y Rate Limiting (`30 req/s`) | `1.24+` | **BSD-2-Clause** | Sí | Conservar aviso BSD-2 en distribuciones personalizadas. |
| **16** | **Docker Engine** *(VPS)* | Ejecución aislada de contenedores Backend y Caché (`Nodo 2`) | Engine Linux | **Apache-2.0** *(Desktop tiene términos distintos)* | Sí (Engine) / Condicional (Desktop) | En servidores usar `Docker Engine (Apache-2.0)`; en PCs de desarrollo verificar cumplimiento de plan gratuito o usar `Podman` (`Apache-2.0`). |

### Alertas Críticas de Compatibilidad y Cumplimiento Detectadas

1. **Alerta #1 (Crítica de Infraestructura) — Cambio de Licencia de Redis (`7.0/7.2` vs `>= 7.4` y `8.0`):**  
   En `G2-P1` (`06-vista-despliegue.md`) se especificó `Redis 7.0 Engine`. Hasta **Redis 7.2.4**, el software mantuvo la licencia permisiva **`BSD-3-Clause`** (100 % código abierto). Sin embargo, desde **Redis 7.4 (marzo de 2024)** Redis Ltd. migró a licencias no-OSI (`RSALv2` / `SSPLv1`, que restringen servicios gestionados o exigen liberar infraestructura bajo SSPL), y en **Redis 8.0** añadió la opción **`AGPLv3`** (copyleft fuerte por red: si se modifica y opera como servicio en red, exige entregar código fuente modificado a los usuarios de la red).  
   - **Acción preventiva en Nuvora:** Fijar en `docker-compose.yml` la etiqueta de imagen **`redis:7.2-alpine` (`BSD-3-Clause`)** o adoptar el fork compatible de la Linux Foundation **`valkey/valkey` (`BSD-3-Clause`)** — evitando el riesgo legal sin cambiar ni una línea de `ioredis`.
2. **Alerta #2 — Bloqueo de Dependencias Copyleft Fuerte (`GPL v3` / `AGPL v3`) en el Código Fuente:**  
   Nuvora se entregará bajo modelo comercial propietario/contrato de desarrollo a medida. Enlazar librerías `GPL v3` en un binario distribuido o `AGPL v3` en servicios web activaría la obligación legal de distribuir todo el código combinado bajo la misma licencia copyleft.  
   - **Acción preventiva:** Política automática de revisión de árbol de dependencias (incluyendo transitivas) en CI (`license-checker`) rechazando licencias `GPL-*`, `AGPL-*` o `SSPL-*`. Todas las `12` dependencias seleccionadas en el inventario son `MIT` o `Apache-2.0` (100 % compatibles).
3. **Alerta #3 — Prohibición de Licencias Educativas en Oferta Comercial:**  
   Aunque el proyecto nació como proyecto formativo en el SENA (`ADSO 3413974`), al estructurar una **propuesta técnica comercial** para el Centro Comercial San Pedro Plaza ningún IDE, herramienta UX (`Figma`), herramienta de contenerización (`Docker Desktop`) ni recurso en la nube con cláusula *«solo uso educativo / sin fines comerciales»* puede permanecer sin licencia comercial o reemplazo libre equivalente debidamente presupuestado.
4. **Alerta #4 — Consolidación de Atribuciones (`MIT` + `Apache-2.0`):**  
   Tanto `MIT` como `Apache-2.0` exigen mantener intactos los avisos de derechos de autor y exención de responsabilidad; `Apache-2.0` (`TypeScript`, `html5-qrcode`, `Docker Engine`) añade preservación de archivos `NOTICE`. Se incorporará un archivo `THIRD_PARTY_NOTICES.md` en el entregable del software.

---

## 3. Decisión y Justificación de la Licencia del Propio Software **Nuvora**

### Alternativas Evaluadas para el Código Propio de Nuvora (`RF-01` a `RF-20`)

| Alternativa | Descripción Legal | Impacto Comercial y Riesgos para Nuvora | Decisión |
|---|---|---|---|
| **Opción 1: Código Abierto Permisivo (`MIT` / `Apache-2.0`)** | Cualquier tercero o competidor comercial podría copiar el motor de cupones QR, reempacarlo y revenderlo sin pagar regalías al equipo ni al centro comercial. | Desprotege la inversión de desarrollo a medida financiada por el contratante y permite clones comerciales directos en centros comerciales competidores. | **Descartada** para el producto completo |
| **Opción 2: Copyleft Fuerte (`GPL v3` / `AGPL v3`)** | Obliga a publicar todo el código derivado y/o código servido en red bajo la misma licencia abierta. | Inviable para un contratante privado (San Pedro Plaza / locatarios) que exige exclusividad operativa y confidencialidad de sus reglas de negocio y seguridad antifraude. | **Descartada** |
| **Opción 3: Licenciamiento Propietario Comercial Mixto (Cesión Patrimonial del Desarrollo a Medida + Licencia de Uso de Núcleo Preexistente)** | Separa contractualmente: **(a) Desarrollo específico para el cliente** (módulos de catálogo San Pedro Plaza, integraciones y vistas personalizadas, cuyos derechos patrimoniales se ceden por escrito con alcance, plazo y territorio según `Ley 23/1982 art. 20` mod. `Ley 1450/2011 art. 28`), y **(b) Componentes/motor reutilizable preexistente del equipo** (motor genérico de cupones efímeros y validadores QR), sobre los cuales el equipo conserva la titularidad y otorga **licencia de uso no exclusiva** al cliente dentro de su sede/contrato. | Protege la inversión del cliente (obtiene control operativo y mantenimiento garantizado sin ambigüedad legal) y protege los activos reutilizables del equipo desarrollador; permite usar libremente las 12 dependencias `MIT/Apache-2.0` cumpliendo atribuciones. | **SELECCIONADA** |

### Justificación Legal y Técnica de la Decisión
1. **Seguridad jurídica ante la Ley 23 de 1982 (art. 20 mod. art. 28 Ley 1450 de 2011):** Como la presunción legal de obras por encargo solo transfiere derechos en la medida necesaria para las actividades habituales del encargante, la propuesta y el contrato de Nuvora documentan por escrito exactamente qué se cede en propiedad patrimonial (personalización e interfaz del cliente) y qué se entrega bajo licencia de uso (motor reutilizable), preservando los **derechos morales inalienables** (`art. 30`) de los autores.
2. **Protección ante Decisión Andina 351 de 1993:** Nuvora queda amparado como obra literaria/soporte lógico desde su creación (`art. 23` y `art. 52`) y prevé el **registro declarativo ante la Dirección Nacional de Derecho de Autor (DNDA)** como medio probatorio de autoría y fecha antes de la entrega final (`art. 53`), recomendando paralelamente el registro marcario de signo distintivo («Nuvora») ante la **SIC** si se comercializa a terceros.
3. **Compatibilidad total con el stack de G2:** Al haber depurado el inventario para usar exclusivamente dependencias `MIT`, `Apache-2.0`, `PostgreSQL License` y `BSD-2/3-Clause` (fijando `Redis <= 7.2.4` o `Valkey`), el software propietario Nuvora cumple el 100 % de las licencias de terceros sin quedar sujeto a divulgación forzada de código (`GPL`/`AGPL`).

---

## 4. Fuentes Públicas Verificadas de Licenciamiento y Tarifas

| Recurso / Proveedor | Enlace Oficial Verificado | Fecha de Consulta | Uso en `A4` |
|---|---|---|---|
| **npm Registry (`package.json` deps)** | `https://registry.npmjs.org/` | `2026-11-30` | Versiones y licencias `MIT`/`Apache-2.0` de los `12` paquetes |
| **Figma Pricing (Professional)** | `https://www.figma.com/pricing/` | `2026-12-01` | Tarifa comercial nominal `USD $20,00/mes` (en reemplazo de licencia educativa) |
| **GitHub Plans & Pricing (Team)** | `https://github.com/pricing` | `2026-12-01` | Tarifa `USD $4,00/usuario/mes` para `3` asientos con repositorio privado e historial CI |
| **Resend Pricing (Pro Plan)** | `https://resend.com/pricing` | `2026-12-01` | Tarifa `USD $20,00/mes` hasta `50.000` correos/mes sin límite diario |
| **Cloudflare Registrar (Dominios)** | `https://www.cloudflare.com/products/registrar/` | `2026-12-01` | Renovación anual al costo de dominio `.com` (`USD $11,17/año`) con DNSSEC |
| **DigitalOcean Pricing (VPS / DBaaS / Spaces)** | `https://www.digitalocean.com/pricing` | `2026-12-01` | Referencia base Cloud (`FT-HW-01` y `FT-HW-02`, detallada en `B1` y `B2`) |
| **Dirección Nacional de Derecho de Autor (DNDA)** | `https://www.derechodeautor.gov.co/` | `2026-11-30` | Registro declarativo de soporte lógico y cesión patrimonial (`Ley 23/1982`, `Decisión 351`) |
