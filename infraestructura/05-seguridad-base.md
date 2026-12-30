# Seguridad base

Lo mínimo que cumple el servidor, cada VM y cada app. Los hallazgos abiertos y riesgos aceptados se llevan en la
auditoría de seguridad (documento confidencial, fuera de este repositorio).

## 1. Servidor físico (Windows)

| Control | Estándar | Comprobar |
|---|---|---|
| Parches | Mensuales, en ventana acordada con TI (reinicia: las VMs se apagan y encienden solas) | `Get-HotFix \| sort InstalledOn -Desc \| select -First 3` |
| Firewall | Encendido en los 3 perfiles; reglas de apps solo en perfil **Domain** | `Get-NetFirewallProfile` |
| SMB | SMB1 apagado; **firma obligatoria** | `Get-SmbServerConfiguration \| fl EnableSMB1Protocol, RequireSecuritySignature` |
| Escritorio remoto | NLA exigido; objetivo: solo IPs de administradores | Anexo A de despliegues/01 |
| Administración remota (RDP 3389, WinRM 5985, Hyper-V 2179) | Objetivo: limitada a IPs de administradores (con iDRAC como respaldo) | Anexo A |
| Antivirus | Defender con protección en tiempo real | `Get-MpComputerStatus` |
| Cuentas | Nominales de dominio; administradores locales solo los necesarios | `Get-LocalGroupMember Administrators` |
| Respaldo | Arcserve diario a otro servidor | [06-respaldos.md](06-respaldos.md) |

## 2. Cada VM (Ubuntu)

| Control | Estándar |
|---|---|
| Actualizaciones | `unattended-upgrades` activo (parches de seguridad automáticos) |
| Firewall | `ufw`: entrada denegada; SSH solo desde `10.10.0.0/24`; solo el puerto interno de la app |
| SSH | Con **llave** de cada administrador (con frase de paso). Recomendado: sin contraseña, sin root, sin X11 (`/etc/ssh/sshd_config.d/00-endurecimiento.conf`) |
| Usuarios | Uno de administración por VM (`<vm>-admin`), en `sudo` y `docker` |
| Secretos | `.env` 600; llaves en `~/.ssh` 600; certificados en `/etc/canonapps/tls` 750 |
| Revisión | `bash ~/auditar.sh` al instalar y cada mes (anexo B de despliegues/01) |

Comandos: [despliegues/01, sección 6](../despliegues/01-app-nueva-en-hyper-v.md#6-dejar-la-vm-segura-dentro-de-la-vm).

## 3. Cada app

| Control | Estándar |
|---|---|
| Transporte | HTTPS con la CA interna; cookies `Secure` ([04-tls-certificados.md](04-tls-certificados.md)) |
| Contenedores | Sin root, solo lectura, sin capacidades ([02-estandar-docker.md](02-estandar-docker.md)) |
| Exposición | Solo nginx publica puerto; API y bases internas |
| Login | Límite de intentos por IP en nginx; con Directorio Activo, nunca guardar contraseñas |
| Bases de datos | Cuenta de la app con el **mínimo** permiso (nunca `db_owner` ni `sa`); el DBA crea las cuentas |
| Versiones | Imágenes con etiqueta + digest; dependencias fijas |
| Excepciones | TLS heredado u otras excepciones: solo con variable de **aceptación explícita**, documentadas y con fecha de revisión |

## 4. Llaves y accesos

| Llave | Dónde | Alcance |
|---|---|---|
| Administración | Perfil de cada persona en el servidor (`%USERPROFILE%\.ssh\id_ed25519`) | Entrar a las VMs |
| Deploy key de GitHub | `~/.ssh/github_app` en la VM de la app | **Solo lectura**, un repositorio |
| Despliegue de Jenkins | `/var/jenkins_home/.ssh/deploy_<app>` | Solo ejecuta el script de despliegue, solo desde 10.10.0.11 |
| Llave TLS | `/etc/canonapps/tls/tls.key` en la VM | Nunca sale de la VM |

## 5. Reglas del equipo

1. Contraseñas **solo** en el gestor de contraseñas. Nunca en chats, correos, capturas ni repositorios.
2. Si una contraseña se compartió por un medio inseguro, **se cambia ese mismo día**.
3. Cuentas nominales; nada de cuentas compartidas de administrador.
4. Para dar acceso: llaves o que la persona escriba su contraseña; nunca dictarla.
5. Todo cambio de red, firewall, cuenta o llave se anota en el inventario con fecha y responsable.
