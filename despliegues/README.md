# Despliegues

Cómo poner una app en el servidor y mantenerla viva.

| Guía | Contenido | Estado |
|---|---|---|
| [01-app-nueva-en-hyper-v.md](01-app-nueva-en-hyper-v.md) | **De cero a producción en el servidor Windows con Hyper-V:** preparar el servidor, decidir IP/puerto, crear la VM, Ubuntu, llave y firewall de la VM, Docker, código desde GitHub, `.env`, instalar, NAT + firewall del servidor, DNS, **HTTPS con la CA interna**, **registro en Jenkins**, respaldos, checklist, estándar de firewall y anexos (revisiones, destrabar una VM, retirar una app) | ✅ |
| `02-actualizar-y-revertir.md` | Desplegar una versión nueva desde Jenkins, regresar a la anterior, restaurar un respaldo | Por escribir |
| [03-errores-comunes.md](03-errores-comunes.md) | Los errores que ya nos salieron, su causa y la solución | ✅ |
| `04-requisitos-de-una-app.md` | Lo que el **repositorio** de una app debe traer para desplegarse igual que las demás (`instalar.sh`, `DEPLOY.md`, compose de producción, respaldo, salud) | Por escribir |
| `apps/` | Lo particular de cada app ya desplegada o por desplegar (Central de Analítica, Business Trip, …) | Por escribir |
