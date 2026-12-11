## Hola, soy Leonardo Olave 👋

Estudiante de Ingeniería en Informática (UNAB) y analista de QA y soporte L2 en Santiago de Chile. Construyo backend en **Python** y me enfoco en que el software funcione bien: lo pruebo, lo automatizo y busco sus errores antes que el usuario.

Vengo del soporte TI, donde aprendí a investigar fallas en sistemas reales. Hoy busco mi primer rol como **desarrollador backend, QA automation o fullstack**, idealmente en fintech o medios de pago.

### Proyectos

Los tres forman un mismo sistema de pagos: backend, pruebas y frontend.

| Proyecto | Qué es | Stack |
|---|---|---|
| [**conciliador-pagos**](https://github.com/LOlaveRuiz/conciliador-pagos) | API de cobros con idempotencia, webhooks firmados con HMAC, máquina de estados y conciliación contra el reporte CSV del procesador | Python · FastAPI · PostgreSQL · SQLAlchemy · Alembic · Docker |
| [**conciliador-qa**](https://github.com/LOlaveRuiz/conciliador-qa) | Suite de QA automatizada de la API: 56 pruebas funcionales, de seguridad, concurrencia y contrato, más prueba de carga. Encontró 4 errores reales, que corregí. | pytest · httpx · Schemathesis · Locust · GitHub Actions |
| [**conciliador-panel**](https://github.com/LOlaveRuiz/conciliador-panel) | Panel web para revisar cobros, crearlos y conciliar el CSV del procesador, con pruebas unitarias y de punta a punta | Vue 3 · TypeScript · Vite · Vitest · Playwright |

Y uno que nace de mi experiencia en soporte:

| Proyecto | Qué es | Stack |
|---|---|---|
| [**sla-tracker**](https://github.com/LOlaveRuiz/sla-tracker) | API de tickets de soporte TI con control de SLA por prioridad (P1 a P4) al estilo ITIL, roles con JWT y métricas de cumplimiento y MTTR | Python · FastAPI · SQLAlchemy · PostgreSQL · pytest · Docker |

**El error favorito que encontré:** la API aceptaba `"monto": true` y creaba un cobro de $1, porque convertía el booleano en número sin avisar. Lo detectó una prueba generada automáticamente desde el contrato OpenAPI. Ahora el monto se valida en modo estricto y hay una prueba para que no vuelva.

### Herramientas

**Backend:** Python, FastAPI, SQL, PostgreSQL, SQLAlchemy, APIs REST  
**Seguridad:** JWT, firma HMAC de webhooks  
**Calidad:** pytest, pruebas de contrato, pruebas de carga, Postman, CI/CD con GitHub Actions  
**Frontend:** Vue 3, TypeScript  
**Infra y soporte:** Docker, Linux, Git, ITIL, soporte N2

### Contacto

[LinkedIn](https://www.linkedin.com/in/leonardo-olave-8025ba241) · lolave093@gmail.com
