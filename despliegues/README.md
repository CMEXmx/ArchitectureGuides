# Despliegues

Cómo poner una app en el servidor y mantenerla viva.

| Guía | Contenido |
|---|---|
| [01-app-nueva-en-hyper-v.md](01-app-nueva-en-hyper-v.md) | **De cero a producción en el servidor Windows con Hyper-V:** preparar el servidor, decidir IP/puerto, crear la VM, Ubuntu, llave y firewall de la VM, Docker, código desde GitHub, `.env`, instalar, NAT + firewall del servidor, DNS, **HTTPS con la CA interna**, **registro en Jenkins**, respaldos, checklist, estándar de firewall y anexos (revisiones, destrabar una VM, retirar una app) |
| [02-actualizar-y-revertir.md](02-actualizar-y-revertir.md) | Actualizar desde Jenkins, qué hacer según cómo termine, revertir (commit, urgente, por etiqueta, `.env`), migraciones y restaurar datos o la VM completa |
| [03-errores-comunes.md](03-errores-comunes.md) | Los errores que ya nos salieron, su causa y la solución |
| [04-requisitos-de-una-app.md](04-requisitos-de-una-app.md) | Lo que el **repositorio** de una app debe traer: archivos, instalador, variables, seguridad en el código, salud y checklist |
| [apps/](apps/README.md) | Ficha de cada app: **Central de Analítica** (producción) y **Business Trip** (por desplegar, con sus pendientes) |
