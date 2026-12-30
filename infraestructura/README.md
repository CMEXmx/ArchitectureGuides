# Infraestructura y estándares

Cómo está montado el servidor de aplicaciones y las reglas que sigue toda app que vive en él.

| Guía | Contenido | Estado |
|---|---|---|
| `01-servidor-y-red.md` | Servidor físico, Hyper-V, VMs, NAT, puertos asignados, firewall de Windows, DNS. Cómo pedir una IP y un puerto nuevos | Por escribir |
| `02-estandar-docker.md` | Forma de un `docker-compose` (base + producción), endurecimiento de contenedores, imágenes fijas, redes, volúmenes, logs, `.env` | Por escribir |
| `03-estandar-nginx.md` | nginx como única puerta: cabeceras de seguridad, límite de intentos de login, API sin publicar, modo HTTP/HTTPS, HSTS | Por escribir |
| `04-tls-certificados.md` | HTTPS con la CA interna: llave en la VM, CSR, `certreq`, permisos, renovación | Por escribir |
| `05-seguridad-base.md` | Lo mínimo de cada VM y del servidor: `ufw`, SSH con llave, actualizaciones, secretos, firma SMB, revisión periódica | Por escribir |
| `06-respaldos.md` | Respaldo de la app (dentro de la VM) + Arcserve (servidor completo) y cómo probar una restauración | Por escribir |
