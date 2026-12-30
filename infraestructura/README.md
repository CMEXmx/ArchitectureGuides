# Infraestructura y estándares

Cómo está montado el servidor de aplicaciones y las reglas que sigue toda app que vive en él.
Los pasos para crear cada pieza están en [despliegues/01](../despliegues/01-app-nueva-en-hyper-v.md); aquí está el
**qué** y el **por qué**.

| Guía | Contenido | Estado |
|---|---|---|
| [01-servidor-y-red.md](01-servidor-y-red.md) | Servidor físico, Hyper-V, red NAT, **tabla de IPs y puertos asignados**, DNS, las tres capas de firewall, salidas de las VMs. Cómo pedir una IP y un puerto | ✅ |
| [02-estandar-docker.md](02-estandar-docker.md) | Compose base + producción, endurecimiento de contenedores, imágenes con digest, redes (solo nginx da la cara), salud, logs, `.env`, volúmenes, el instalador y checklist | ✅ |
| [03-estandar-nginx.md](03-estandar-nginx.md) | nginx como única puerta: cabeceras de seguridad, límite de intentos de login, API sin publicar, HTTP/HTTPS en el mismo puerto, HSTS | ✅ |
| [04-tls-certificados.md](04-tls-certificados.md) | La CA interna, reglas, emitir, renovar y **tabla de certificados con su vencimiento** | ✅ |
| [05-seguridad-base.md](05-seguridad-base.md) | Lo mínimo del servidor, de cada VM y de cada app; llaves y accesos; reglas del equipo | ✅ |
| [06-respaldos.md](06-respaldos.md) | Respaldo de la app + Arcserve, estado actual, cómo probar una restauración | ✅ |
