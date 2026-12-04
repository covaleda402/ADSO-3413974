# A2 · Fichas Técnicas Diligenciadas (Variante C · Proyecto Nuvora)

**Proyecto Formativo:** Nuvora — Plataforma Transaccional Gastronómica (Caso: Centro Comercial San Pedro Plaza, Neiva)  
**Programa:** Tecnología en Análisis y Desarrollo de Software (ADSO) · Ficha `3413974`  
**Autor:** `@covaleda402`  
**Actividad:** Guía 3 · Producto 1 (`G3-P1-covaleda`) · Competencia `220501094` (RAP `593060` · Criterio `C2`)  
**Variante Aplicada:** **Variante C** (`250` usuarios totales, `60` concurrentes pico, `3` zonas/sedes operativas, `99,5 %` disponibilidad mensual, tope Año 1 `$110.000.000 COP`)  
**Plantilla Base:** [`01-formato-ficha-tecnica.md`](./01-formato-ficha-tecnica.md) *(todos los 14 campos y formato de tabla Campo 07 reproducidos exactamente)*  
**Fecha de elaboración:** `2026-12-01` · **Versión:** `1.0`

---

## Resumen de Fichas Entregadas (`4` Fichas — Cero Marcas Comerciales Obligatorias)

| Código | Bien / Servicio Genérico (Sin Marca) | Categoría (`C2`) | Trazabilidad G2 / Variante C | Mínimo Caract. Medibles |
| :---: |---|---|---| :---: |
| **`FT-SW-01`** | Plataforma Web Progresiva y API Modular **Nuvora** *(software propio a medida)* | Software propio | `G2-P1` (`4 capas`, `6 componentes`), `G2-P2` (`10 tablas/64 col.`), `250` usuarios / `60` concurrentes | `8` *(>= 6)* |
| **`FT-SW-02`** | Servicio Administrado de Mensajería Transaccional y Gestión DNS/TLS *(SaaS)* | Software / Servicio Cloud | `RF-03`, `RNF-02` (`TLS 1.3`), `250` cuentas y `3` zonas/sedes | `7` *(>= 6)* |
| **`FT-HW-01`** | Servidor Virtual Cloud de Aplicación, Proxy y Caché en Memoria (`IaaS`) | Hardware / Infraestructura | `Nodo 2` de `G2-P1/06-vista-despliegue` + entorno Staging (`POL-DIS-02`), `60` concurrentes | `8` *(>= 6)* |
| **`FT-HW-02`** | Clúster de Base de Datos Relacional en Red Privada VPC + Repositorio de Respaldos (`DBaaS/S3`) | Hardware / Infraestructura | `Nodo 3` de `G2-P1/06-vista-despliegue`, `10 tablas 3FN`, backups `30 días` (`POL-DIS-01`) | `8` *(>= 6)* |

> **Nota sobre `Nodo 1` (Dispositivos Clientes de G2):** Los teléfonos inteligentes de los visitantes (`PWA`) y las tabletas/computadores de mostrador con lector óptico en las cajas de los restaurantes (`POS`) son infraestructura preexistente propiedad de los usuarios finales y locatarios; por alcance de `G1`/`G2`, no se adquieren equipos de punto de venta, y sus requisitos de compatibilidad web se especifican en el Campo `08` de `FT-SW-01`.
>
> **Nota de Trazabilidad y Actualización Técnica (`G1` / `G2` → `G3`):**  
> 1. **Numeración consolidada de RNF:** Estas fichas utilizan la numeración de [`G2-P1/01-ficha-interpretacion-plataforma.md`](../../../06-architecture/04-evidence-learning/G2-P1-covaleda/01-ficha-interpretacion-plataforma.md) (`RNF-05` Usabilidad, `RNF-06` Disponibilidad `08:00 a. m.–10:00 p. m.`, `RNF-07` Mantenibilidad, `RNF-08` Resiliencia código `8` car. y `bcrypt >= 12`), que reordenó y refinó los `RNF05..RNF10` preliminares de `G1-P1`.  
> 2. **Regla `RN-01`:** `1` cupón activo por promoción cada `24 h` (`G1-P2/01`) y máximo `3` cupones activos simultáneos en billetera (`G1-P2/05`, `G2-P2/01`).  
> 3. **Ajustes técnicos sobre `G2-P1`:** Se actualiza la accesibilidad de `WCAG 2.1 AA` a **`W3C WCAG 2.2 AA`**, la imagen caché de `Redis 7.0` a **`Redis <= 7.2.4 / Valkey (BSD-3-Clause)`** (`A4` Alerta #1), el S.O. objetivo a `Ubuntu 22.04/24.04 LTS` y el umbral de reinicio automático de contenedores Docker de `< 3 s` a **`<= 5 s`** (`FT-HW-01` #6) para contemplar arranque completo con *healthcheck*.

---

## Ficha Técnica `FT-SW-01` — Plataforma Web Progresiva y API Transaccional Nuvora (Sistema Propio)

| N.º | Campo | Contenido Diligenciado |
| :---: |---|---|---|
| **01** | **Código de Identificación** | `FT-SW-01` |
| **02** | **Categoría y Tipo de Ítem** | Software propio (desarrollo a medida Full-Stack Web + API REST/WebSockets) |
| **03** | **Nombre Genérico del Bien o Servicio** | Plataforma Web Progresiva (*PWA*) y Backend Transaccional de Catálogo Gastronómico y Cupones QR Dinámicos (**Nuvora**) |
| **04** | **Descripción Técnica y Función en Nuvora** | Sistema modular en 4 capas limpias (*Presentación, Aplicación, Dominio e Infraestructura*) sin saltos de capa, compuesto por PWA para visitantes, consola de locatarios/administrador y terminal web POS de validación atómica en caja para la plazoleta de comidas de San Pedro Plaza. |
| **05** | **Cantidad y Unidad de Medida** | `1` sistema software productivo integral (`6` módulos / `20 RF` / `10 RNF`) dimensionado para **`250` usuarios registrados**, **`60` concurrentes en pico** y **`3` zonas/sedes** operativas *(Variante C)*. |
| **06** | **Referente de Origen y Trazabilidad G1/G2** | `RF-01` a `RF-20`, `RN-01` a `RN-07`, `RNF-01` a `RNF-10` (`G1-P2/07`), patrones `Strategy` y `Facade`, `6` componentes (`G2-P1/05`), `10` tablas/64 columnas (`G2-P2/04`). |
| **07** | **Características Técnicas Medibles** | *(Diligenciar en la tabla del Campo 07 a continuación — 8 filas verificables)* |
| **08** | **Compatibilidad e Interoperabilidad** | Compatible con navegadores estándar vigentes (**Chrome, Firefox, Safari, Edge**) en viewports móviles (`360–430 px`) y escritorio (`>= 1024×768 px`), comunicación `HTTPS/WSS` puerto `443`, `JSON` UTF-8 y motor **PostgreSQL 15+** / caché compatible protocolo Redis (`BSD-3-Clause`). Sin dependencia de marcas propietarias de hardware lector (admite cámara web o escáner HID estándar + código manual `8` car.). |
| **09** | **Normas Legales y Estándares Aplicables** | `Ley 1581 de 2012` y `Decreto 1074 de 2015` (autorización previa/expresa en `RF-01`), `Ley 23 de 1982` (`art. 20` mod. `Ley 1450/2011 art. 28`), `Decisión Andina 351 de 1993`, `Ley 1273 de 2009`, `ISO/IEC 25010`, `ISO/IEC 27001:2022` y `W3C WCAG 2.2 AA`. |
| **10** | **Seguridad y Tratamiento de Datos** | Hash irreversible `bcrypt` (costo `>= 12`), tokens `JWT` firmados, cupones QR con entropía criptográfica y firma `HMAC-SHA256`, bloqueo pesimista `SELECT ... FOR UPDATE` (`ACID`), mascaramiento de PII en vista POS (`rol LOCATARIO`) y `bitacora_canje` inmutable con hash SHA-256 (`G2-P2/06`). |
| **11** | **Modelo de Licenciamiento / Acceso** | **Licencia Propietaria Comercial Mixta:** cesión patrimonial escrita de módulos a medida del contratante + licencia de uso de utilidades base reutilizables; dependencias 100 % `MIT` / `Apache-2.0` (`04-dimensionamiento-licencias.md`). |
| **12** | **Garantía, Soporte y ANS Esperado** | Garantía de corrección de defectos de código de **`90` días calendario** post-despliegue; disponibilidad objetivo **`>= 99,5 %` mensual** (`Variante C`); respuesta a incidente crítico S1 `<= 1 hora`. |
| **13** | **Criterios de Aceptación y Prueba de Recepción** | Superación del 100 % de pruebas funcionales (`RF-01..20`), prueba de concurrencia doble canje (`0` duplicados), prueba de carga a `60` usuarios con `p95 <= 1,5 s` y auditoría `Lighthouse` accesibilidad `>= 90/100`. |
| **14** | **Observaciones, Supuestos y Control de Versión** | `v1.0` · Fecha `2026-12-01` · Autor `@covaleda402` · Supuesto Variante C: `250` usuarios totales (`75` cuentas operativas en `3` zonas de San Pedro Plaza + `175` usuarios piloto/admin). Excluye pasarelas de pago y domicilios (`G1/G2`). |

### Campo 07 · Características Técnicas Medibles (`FT-SW-01`)

|  #  | Parámetro Técnico | Valor Mínimo / Requerido | Unidad de Medida | Método de Verificación Objetivo |
| :-: | --- | --- | --- | --- |
|  1  | Tiempo de respuesta en validación y redención POS (`RNF-01`) | `<= 1,5` (percentil 95) | segundos (`s`) | Prueba de carga (`k6`/`Artillery`) con `60` usuarios concurrentes midiendo `p95` de `POST /api/cupones/redimir`. |
|  2  | Concurrencia sostenida en pico sin error HTTP 5xx (`Variante C`) | `>= 60` | usuarios simultáneos | Prueba de estrés programada en ambiente *Staging* verificando `0 %` de fallos 5xx durante 15 min continuos. |
|  3  | Integridad contra doble redención concurrente (`RN-04`, `RNF-04`) | `0` | cupones duplicados canjeados | Test paralelo automatizado (`20` peticiones simultáneas al mismo código) verificando `1` HTTP 200 y `19` rechazos 409 + constraint `UNIQUE`. |
|  4  | Costo computacional mínimo de dispersión de contraseñas (`RNF-02`) | `>= 12` | rondas (`cost factor` bcrypt) | Inspección de configuración del servicio `AuthService` y verificación de prefijo `$2b$12$` en `usuario.hash_password`. |
|  5  | Cifrado obligatorio en tránsito cliente–servidor (`POL-CON-02`) | `TLS 1.3` (`TLS >= 1.2` máx. fallback rechazado < 1.2) | versión protocolo | Escaneo externo automatizado (`SSL Labs` / `nmap --script ssl-enum-ciphers`) sobre puerto `443`. |
|  6  | Nivel de accesibilidad web móvil e interfaz POS (`WCAG 2.2`) | `>= 90` (contraste `>= 4,5:1`; área táctil `>= 48×48 px`) | puntos (`0–100`) / px / ratio | Auditoría automatizada **Google Lighthouse / axe-core** sobre pantallas `M-01`, `M-02` y `M-03` en viewport `390×844`. |
|  7  | Caducidad automática de cupones desde emisión (`RN-02`) | `120` (`2` horas exactas contra reloj BD) | minutos (`min`) | Prueba temporal verificando rechazo automático al minuto `121` contra `CURRENT_TIMESTAMP` del servidor SQL. |
|  8  | Cobertura funcional y estructura de datos normalizada (`G2-P2`) | `20` RF / `10` tablas / `64` columnas `3FN` | conteo verificado | Ejecución del script DDL SQL en PostgreSQL 15+ con `0` errores y matriz de trazabilidad `100 %` aprobada. |

---

## Ficha Técnica `FT-SW-02` — Servicio Administrado de Correo Transaccional y Gestión DNS/TLS (SaaS)

| N.º | Campo | Contenido Diligenciado |
| :---: |---|---|---|
| **01** | **Código de Identificación** | `FT-SW-02` |
| **02** | **Categoría y Tipo de Ítem** | Software / Servicio en la Nube (`SaaS` correo transaccional API/SMTP + registrador DNS/TLS) |
| **03** | **Nombre Genérico del Bien o Servicio** | Servicio SaaS de Envío Transaccional de Correos Electrónicos (`API/SMTP`) y Registro de Dominio Público `.com`/`.co` con DNSSEC y Certificados TLS Automatizados |
| **04** | **Descripción Técnica y Función en Nuvora** | Servicio externo encargado de despachar enlaces temporales efímeros de recuperación de contraseña (`RF-03`) y notificaciones operativas de cuentas/promociones, junto con la resolución DNS segura del dominio institucional y emisión de certificados `TLS 1.3` sobre `Nginx`. |
| **05** | **Cantidad y Unidad de Medida** | `1` suscripción SaaS mensual de envío transaccional (`hasta 50.000 correos/mes`) + `1` dominio público anual (`1` dominio único cubriendo las `3` zonas mediante subrutas/subdominios). |
| **06** | **Referente de Origen y Trazabilidad G1/G2** | `RF-03` (Recuperación de contraseña por correo), `RNF-02` (`HTTPS/TLS 1.3` obligatorio) y `ComponenteAutenticacion` (`G2-P1/05`). |
| **07** | **Características Técnicas Medibles** | *(Diligenciar en la tabla del Campo 07 a continuación — 7 filas verificables)* |
| **08** | **Compatibilidad e Interoperabilidad** | Integración nativa mediante `API REST HTTPS` o protocolo estándar `SMTP sobre TLS (puerto 587/465)` con `Node.js 20+ LTS / NestJS`, y registros estándar DNS (`A`, `CNAME`, `TXT`, `MX`). Sin dependencia de SDK propietario exclusivo. |
| **09** | **Normas Legales y Estándares Aplicables** | `Ley 1581 de 2012` y `Decreto 1074 de 2015 arts. 2.2.2.25.5.1/.2` (el proveedor SMTP recibe solo correo destinatario como Encargado bajo contrato de transmisión), `Ley 527 de 1999`, estándares `RFC 7208 (SPF)`, `RFC 6376 (DKIM)` y `RFC 7489 (DMARC)`. |
| **10** | **Seguridad y Tratamiento de Datos** | Cifrado `TLS` obligatorio en envío, claves API revocables por entorno, prohibición al proveedor de retener o comercializar direcciones de titulares y retención mínima de logs de entrega (`<= 30 días`). |
| **11** | **Modelo de Licenciamiento / Acceso** | Suscripción SaaS comercial mensual (correo transaccional) + suscripción anual de registro DNS con renovación automática; prohibido usar cuentas gratuitas personales sin soporte SLA ni contratos educativos. |
| **12** | **Garantía, Soporte y ANS Esperado** | Disponibilidad contractual del proveedor **`>= 99,5 %` mensual** (alineada con `Variante C`), soporte técnico vía ticket con respuesta `<= 24 h` y renovación automática de certificados cada `<= 60 días`. |
| **13** | **Criterios de Aceptación y Prueba de Recepción** | Validación `10/10` en pruebas DNS (`SPF=PASS`, `DKIM=PASS`, `DMARC=PASS`), prueba de envío real desde *Staging* recibida en bandeja principal en `<= 10 s` y certificado `TLS 1.3` válido sin alertas en navegador. |
| **14** | **Observaciones, Supuestos y Control de Versión** | `v1.0` · Fecha `2026-12-01` · Autor `@covaleda402` · Aunque `250` usuarios generan < `1.500` correos/mes en uso normal, se exige plan comercial pro (`>= 50.000/mes` sin tope diario estricto) para evitar bloqueos durante campañas o auditorías en `3` zonas. |

### Campo 07 · Características Técnicas Medibles (`FT-SW-02`)

|  #  | Parámetro Técnico | Valor Mínimo / Requerido | Unidad de Medida | Método de Verificación Objetivo |
| :-: | --- | --- | --- | --- |
|  1  | Cupo mensual garantizado de correos transaccionales sin límite diario restrictivo | `>= 50.000` | correos / mes | Verificación de cuota vigente en panel del proveedor contratado y prueba de ráfaga API. |
|  2  | Latencia máxima de despacho SMTP/API hasta bandeja del destinatario | `<= 10` | segundos (`s`) | Prueba funcional automatizada de `RF-03` midiendo marca de envío API vs recepción en buzón de prueba. |
|  3  | Disponibilidad mensual de la API de mensajería y resolución DNS | `>= 99,5` | % mensual | Consulta del *Status Page* histórico y SLA contractual publicado por el proveedor. |
|  4  | Autenticación criptográfica de remitente (`SPF`, `DKIM`, `DMARC`) | `100 %` (`3/3` registros válidos) | registros aprobados | Inspección de cabeceras de correo de prueba y herramienta de diagnóstico (`dig TXT` / `MXToolbox`). |
|  5  | Trazabilidad de estado de entrega (*delivered / bounced*) | `>= 15` | días de retención de logs | Consulta vía webhook / panel API de eventos de entrega y rebote por identificador de envío. |
|  6  | Vigencia mínima de renovación de certificado SSL/TLS automatizado (`ACME`) | `>= 90` (renovación automática a `<= 60`) | días | Inspección de certificado X.509 expuesto en puerto `443` mediante `openssl s_client`. |
|  7  | Tasa de entregabilidad declarada / ausencia en listas negras | `>= 98` | % entregabilidad | Verificación de reputación de IP/dominio de envío (`MXToolbox Blacklist Check = 0 listings`). |

---

## Ficha Técnica `FT-HW-01` — Servidor Virtual Cloud de Aplicación, Proxy Inverso y Caché (`IaaS`)

| N.º | Campo | Contenido Diligenciado |
| :---: |---|---|---|
| **01** | **Código de Identificación** | `FT-HW-01` |
| **02** | **Categoría y Tipo de Ítem** | Hardware / Infraestructura Cloud (`IaaS` — Máquinas Virtuales VPS Linux) |
| **03** | **Nombre Genérico del Bien o Servicio** | Servidor Virtual Privado Cloud (`VPS`) de Aplicación Contenerizada + Nodo Secundario de Preproducción (*Staging*) |
| **04** | **Descripción Técnica y Función en Nuvora** | Materializa físicamente el **`Nodo 2` de `G2-P1/06-vista-despliegue`**: aloja el sistema operativo Linux, Proxy Inverso `Nginx 1.24+` (terminación `TLS 1.3` y *Rate Limiting*), el contenedor `Docker` del Backend **NestJS / Node.js** (API REST + WebSockets WSS) y el contenedor `Docker` de caché en memoria **Redis 7.2 / Valkey** (`TCP 6379`). Incluye instancia adicional de preproducción (*Staging*) para el simulacro mensual de restauración exigido en `POL-DIS-02` (`G2-P2`). |
| **05** | **Cantidad y Unidad de Medida** | **`2` instancias VPS Linux** (`1` instancia Producción `4 vCPU / 8 GB RAM` para soportar pico de **`60` concurrentes** en `3` zonas + `1` instancia Staging `2 vCPU / 4 GB RAM` para QA y simulacros mensuales `POL-DIS-02`). |
| **06** | **Referente de Origen y Trazabilidad G1/G2** | `Nodo 2` de [`06-vista-despliegue.md`](../../../06-architecture/04-evidence-learning/G2-P1-covaleda/06-vista-despliegue.md), `RNF-01`, `RNF-06`, `POL-CON-02` y `POL-DIS-02` de [`06-politicas-seguridad-datos.md`](../../../06-architecture/04-evidence-learning/G2-P2-covaleda/06-politicas-seguridad-datos.md). |
| **07** | **Características Técnicas Medibles** | *(Diligenciar en la tabla del Campo 07 a continuación — 8 filas verificables)* |
| **08** | **Compatibilidad e Interoperabilidad** | Arquitectura estándar `x86_64` o `ARM64` ejecutando **Ubuntu Server 22.04/24.04 LTS**, compatible con **Docker Engine (`Apache-2.0`)**, conectividad IPv4 dedicada, red privada VPC hacia `FT-HW-02` (`TCP 5432`) y reglas de firewall perimetral (`443/HTTPS` abierto, `22/SSH` solo por llave privada/bastión). Sin atadura a marca propietaria de hipervisor. |
| **09** | **Normas Legales y Estándares Aplicables** | `ISO/IEC 27001:2022` (control perimetral y segmentación de ambientes Producción vs Staging), `ISO/IEC 25010` (eficiencia/fiabilidad) y `Decreto 1074 de 2015 art. 2.2.2.25.5.2` (contrato de transmisión con el proveedor cloud). |
| **10** | **Seguridad y Tratamiento de Datos** | Acceso administrativo exclusivo por llave criptográfica `Ed25519/RSA >= 4096 bits`, firewall `UFW`/Cloud Firewall bloqueando todo puerto distinto a `443` y `22` restringido, protección DoS en Nginx (`30 req/s`) y aislamiento de red interna Docker para puerto `6379`. |
| **11** | **Modelo de Licenciamiento / Acceso** | Servicio IaaS bajo **suscripción mensual** (pago por mes o por hora con tope mensual); sistema operativo Linux y Docker Engine (`Apache-2.0`) sin costo adicional de licencia. |
| **12** | **Garantía, Soporte y ANS Esperado** | SLA del proveedor IaaS **`>= 99,9 %`** mensual en infraestructura base (indispensable para asegurar **`>= 99,5 %`** de servicio punta a punta en `Variante C`), copias snapshot automáticas semanales y soporte 24/7 por ticket. |
| **13** | **Criterios de Aceptación y Prueba de Recepción** | Aprovisionamiento verificado con `lscpu`, `free -h`, `df -h`, test de red VPC privada hacia `FT-HW-02`, latencia de caché `< 5 ms` y prueba de reinicio automático `docker compose` (`restart: always` en `< 5 s`). |
| **14** | **Observaciones, Supuestos y Control de Versión** | `v1.0` · Fecha `2026-12-01` · Autor `@covaleda402` · Región recomendada: Costa Este EE. UU. (`us-east` / `NYC` / `Virginia`) para baja latencia (`~50–75 ms`) hacia Neiva, Colombia y cumplimiento de contrato de transmisión `Decreto 1074`. |

### Campo 07 · Características Técnicas Medibles (`FT-HW-01`)

|  #  | Parámetro Técnico | Valor Mínimo / Requerido | Unidad de Medida | Método de Verificación Objetivo |
| :-: | --- | --- | --- | --- |
|  1  | Procesamiento de cómputo (Instancia Producción / Staging) | `>= 4` (Prod) / `>= 2` (Staging) | vCPU | Ejecución de comando `nproc` y `lscpu` tras aprovisionamiento en consola SSH. |
|  2  | Memoria RAM asignada (Instancia Producción / Staging) | `>= 8` (Prod) / `>= 4` (Staging) | GiB / GB | Ejecución de comando `free -m` verificando memoria física sin swap forzado. |
|  3  | Almacenamiento local de alto desempeño (`SSD / NVMe`) | `>= 160` (Prod) / `>= 80` (Staging) | GB | Verificación con `df -h` y prueba básica de escritura IOPS (`fio`/`dd`). |
|  4  | Tráfico mensual saliente incluido para `60` concurrentes y PWA | `>= 4.000` (`4` TB) | GB / mes | Revisión de especificación oficial del plan contratado y medidor de consumo mensual en panel cloud. |
|  5  | Disponibilidad mensual garantizada del nodo IaaS (SLA proveedor) | `>= 99,9` (sostiene `99,5 %` total app) | % mensual | Validación del SLA contractual publicado por el proveedor y sonda externa `/api/health`. |
|  6  | Tiempo máximo de recuperación de contenedor ante fallo de proceso | `<= 5` | segundos (`s`) | Prueba controlada (`docker kill` en Staging) midiendo recuperación vía `restart: always`. |
|  7  | Latencia de red hacia la ciudad de operación (`Neiva, Colombia`) | `<= 90` (RTT promedio) | milisegundos (`ms`) | Prueba de conectividad `ping` / `curl -w %{time_connect}` desde terminal en Colombia. |
|  8  | Copias instantáneas automáticas del servidor completo (*Snapshots*) | `>= 1` semanal (retención `4` semanas) | copias / semana | Verificación de política de respaldo automático activa en panel de infraestructura del proveedor. |

---

## Ficha Técnica `FT-HW-02` — Instancia Aislada de Base de Datos Relacional en VPC y Respaldos S3 (`DBaaS/Storage`)

| N.º | Campo | Contenido Diligenciado |
| :---: |---|---|---|
| **01** | **Código de Identificación** | `FT-HW-02` |
| **02** | **Categoría y Tipo de Ítem** | Hardware / Infraestructura Cloud (`DBaaS` Base de Datos VPC + Almacenamiento Objeto S3) |
| **03** | **Nombre Genérico del Bien o Servicio** | Clúster/Instancia Administrada de Base de Datos Relacional **PostgreSQL 15+** en Red Privada Aislada (`VPC`) + Repositorio de Objetos Compatible **S3** para Respaldos Cifrados |
| **04** | **Descripción Técnica y Función en Nuvora** | Materializa el **`Nodo 3` de `G2-P1/06-vista-despliegue`**: aloja las `10` tablas y `64` columnas 3FN en PostgreSQL 15+ con soporte de transacciones ACID (`SELECT ... FOR UPDATE`), índices B-Tree e inmutabilidad de `bitacora_canje`, acompañado de un repositorio externo S3 cifrado para almacenar los volcados diarios `pg_dump` durante 30 días (`POL-DIS-01`). |
| **05** | **Cantidad y Unidad de Medida** | **`1` nodo administrado PostgreSQL 15+** (`2 vCPU / 4 GB RAM / >= 60 GB NVMe`) + **`1` bucket de almacenamiento S3** (`>= 250 GiB` capacidad base) dimensionado para **`250` usuarios**, **`60` concurrentes** y retención de `30` días en `3` zonas. |
| **06** | **Referente de Origen y Trazabilidad G1/G2** | `Nodo 3` (`G2-P1/06`), esquema DDL [`05-script-creacion-tablas.sql`](../../../06-architecture/04-evidence-learning/G2-P2-covaleda/05-script-creacion-tablas.sql), `RNF-04` (`ACID`), `POL-INT-01..03`, `POL-DIS-01..02` (`G2-P2/06`). |
| **07** | **Características Técnicas Medibles** | *(Diligenciar en la tabla del Campo 07 a continuación — 8 filas verificables)* |
| **08** | **Compatibilidad e Interoperabilidad** | Compatible 100 % con protocolo nativo **PostgreSQL 15+ (`TCP 5432`)**, extensión `pgcrypto`, `TypeORM` / `node-postgres (pg)` y estándar de API **Amazon S3 (`HTTPS 443`)** para agente cron de respaldos. Sin dependencias propietarias cerradas (migrable por `pg_dump`/`pg_restore`). |
| **09** | **Normas Legales y Estándares Aplicables** | `Ley 1581 de 2012` y `Decreto 1074 de 2015 arts. 2.2.2.25.5.1/.2` (cláusula obligatoria de encargado y seguridad para almacenamiento de datos personales), `Ley 1273 de 2009`, `ISO/IEC 27001:2022` (cifrado en reposo, segregación VPC, backups) e `ISO/IEC 25010`. |
| **10** | **Seguridad y Tratamiento de Datos** | **Cero exposición a internet público** (lista blanca IP privada exclusiva desde `FT-HW-01` por `TCP 5432` con SSL obligatorio), cifrado de disco y backups `AES-256`, roles DB mínimos (`VISITANTE`, `LOCATARIO`, `ADMINISTRADOR`) sin permiso `DELETE` en bitácora y volcado diario cifrado hacia S3. |
| **11** | **Modelo de Licenciamiento / Acceso** | Motor **PostgreSQL License** (`$0` por licencia de motor) + **suscripción mensual administrada (`DBaaS` + `S3`)** incluyendo respaldos automatizados, parches del motor y monitoreo de salud. |
| **12** | **Garantía, Soporte y ANS Esperado** | SLA proveedor **`>= 99,5 %`–`99,9 %` mensual**; **RPO `<= 24 h`** (copia completa `03:00 a. m.` + backups automáticos diarios del proveedor, `PITR` opcional); **RTO `<= 4 h`** verificado mensualmente en `Staging`. |
| **13** | **Criterios de Aceptación y Prueba de Recepción** | Ejecución limpia del DDL completo (`10` tablas, `64` columnas, `13` FKs, `16` CHECKs, `5` UNIQUEs, `7` índices), prueba de denegación de acceso externo desde IP pública a puerto `5432` y simulacro real de restauración desde bucket S3 hacia `Staging`. |
| **14** | **Observaciones, Supuestos y Control de Versión** | `v1.0` · Fecha `2026-12-01` · Autor `@covaleda402` · Se elige instancia administrada aislada de `2 vCPU / 4 GB RAM` (separada del VPS de app) para mantener estrictamente el diagrama de `3` nodos de G2 (`Nodo 2` y `Nodo 3` independientes) y soportar pool de hasta `100+` conexiones bajo pico de `60` usuarios. |

### Campo 07 · Características Técnicas Medibles (`FT-HW-02`)

|  #  | Parámetro Técnico | Valor Mínimo / Requerido | Unidad de Medida | Método de Verificación Objetivo |
| :-: | --- | --- | --- | --- |
|  1  | Versión y estándar del motor relacional ACID | `>= 15.0` (PostgreSQL compatible 100 % ANSI SQL) | versión mayor | Consulta SQL `SELECT version();` tras la creación del clúster. |
|  2  | Procesamiento y memoria RAM dedicada de base de datos | `>= 2` vCPU / `>= 4` GB RAM | vCPU / GB | Verificación de métricas de hardware en panel DBaaS y `SHOW shared_buffers;`. |
|  3  | Almacenamiento rápido NVMe/SSD para datos e índices | `>= 60` (escalable `>= 115` GB) | GB | Consulta de capacidad en panel DBaaS y `SELECT pg_database_size('nuvora');`. |
|  4  | Capacidad mínima de conexiones concurrentes (`max_connections`) | `>= 97` (recomendado `>= 100` con pooling) | conexiones simultáneas | Consulta `SHOW max_connections;` verificando margen sobre pico de `60` concurrentes. |
|  5  | Aislamiento de red perimetral (puerto `TCP 5432`) | `0` puertos públicos expuestos (`100 %` VPC privada + SSL) | puertos expuestos a WAN | Escaneo `nmap -p 5432 <ip_publica>` y verificación `SHOW ssl;` = `on`. |
|  6  | Cifrado en reposo de volúmenes y backups externos | `AES-256` obligatorio | algoritmo estándar | Verificación de política de cifrado habilitada en el volumen de BD y propiedades del bucket S3. |
|  7  | Capacidad de almacenamiento externo S3 y retención de copias (`POL-DIS-01`) | `>= 250` GB / retención `>= 30` días rotativos | GB / días | Verificación de cuota de bucket S3 y política *Lifecycle* con `30` copias diarias verificadas. |
|  8  | Objetivos de recuperación ante desastres (`RPO` / `RTO`) | `RPO <= 24` h / `RTO <= 4` h | horas (`h`) | Registro cronometrado en acta de simulacro mensual de restauración sobre instancia *Staging* (`POL-DIS-02`). |
