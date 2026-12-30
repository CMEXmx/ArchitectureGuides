# Errores comunes y su solución

Errores que ya nos salieron desplegando en el servidor Windows con Hyper-V. Busca el texto del error con Ctrl+F.

## Consola y pegado

| Síntoma | Causa | Solución |
|---|---|---|
| `'clear'` / `'Get-VMDvdDrive' is not recognized as an internal or external command` | Estás en **CMD** | Escribe `powershell` |
| `sudo : The term 'sudo' is not recognized` | Comando de Linux en el PowerShell de Windows | Entra a la VM (`ssh usuario@10.10.0.X`) |
| `The token '&&' is not a valid statement separator` | Comando de Linux en PowerShell 5.1 | Córrelo dentro de la VM; en PowerShell 5.1 se usa `;` |
| Comando cortado o con `^M` al inicio (`sudo' not found`), `.en` en vez de `.env` | El pegado metió caracteres o perdió letras | Un comando a la vez, empezando en la primera letra; bloques largos con `cat > archivo <<'EOF'` |
| Líneas revueltas tras un `apt-get`; solo corrió el primer comando de un bloque | `apt` o el pegado se «comen» las líneas | Guardar los comandos en un script y ejecutarlo, o pegarlos uno por uno |
| `git commit -m @'…'@` en PowerShell da `pathspec '…' did not match` | PowerShell 5.1 parte el mensaje si lleva comillas dobles | Mensajes de commit sin comillas dobles |
| `ERR_FILE_NOT_FOUND` al abrir `\\servidor\recurso` | Se abrió en el navegador | Explorador de archivos: **Win+R** › `\\servidor\recurso` |

## Instalación de la VM

| Síntoma | Causa | Solución |
|---|---|---|
| «hash no coincide» del ISO | Error al leer `SHA256SUMS` como bytes | Bajar `SHA256SUMS` con `curl.exe` y comparar con `Get-FileHash` (guía, 1.2) |
| No sale la `/` en el instalador | Distribución de teclado | `/` del teclado numérico o **Shift+7** |
| Ubuntu no arranca (Secure Boot) | Plantilla de arranque de Windows | `Set-VMFirmware -SecureBootTemplate MicrosoftUEFICertificateAuthority` |
| La VM solo usa la mitad del disco | En *Storage* no se extendió `ubuntu-lv` | `sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv` (en caliente) |
| No recuerdas el usuario de la VM | — | Recovery mode o `init=/bin/bash` (`ls /home`); si la VM está vacía, reinstalar |
| VM en *Stopping* que no termina; `Stop-VM … current state` | Apagado trabado | Cerrar **solo** su `vmwp.exe` por el Id de la VM (guía, anexo C) |
| `Get-VM` falla: «…Virtual Machine Management service…» | Servicio `vmms` detenido | `Start-Service vmms` (no apaga las VMs que corren) |

## SSH y GitHub

| Síntoma | Causa | Solución |
|---|---|---|
| `Permission denied` por SSH | Usuario mal escrito (`data_admin` ≠ `data-admin`) o contraseña con símbolos y otro teclado | `whoami` en la consola de la VM; contraseña temporal solo alfanumérica |
| SSH se queda tras `Local version string` | `sshd` sin llaves tras un apagado forzado | Consola: `sudo ssh-keygen -A && sudo systemctl restart ssh`; servidor: `ssh-keygen -R IP` |
| `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED` | La IP se usó antes con otra VM | Servidor: `ssh-keygen -R 10.10.0.X` |
| `ssh -T git@github.com` se queda pasmado | Puerto 22 a internet bloqueado | `~/.ssh/config` con `ssh.github.com` puerto 443 (guía, sección 8) |
| La huella en Jenkins dice `10.10.0.X` y en la VM `root@…` | Es solo la etiqueta | Compara únicamente el `SHA256:` |

## Docker y la app

| Síntoma | Causa | Solución |
|---|---|---|
| `Docker no responde. ¿…grupo docker?` / `permission denied … docker.sock` | El grupo aún no aplica | `exit` y volver a entrar; `sudo usermod -aG docker USUARIO` (**G** mayúscula) |
| `ls` no muestra `.env` | Archivos con punto ocultos | `ls -la`; debe llamarse exactamente `.env` |
| URL con espacio (`APP_URL= http://…`) | Pegado con espacio | `grep -nE '^[A-Z_]+= ' .env` y corregir |
| `failed to resolve reference "mcr.microsoft.com/…@sha256:…": not found` | El proveedor borró ese digest de una etiqueta flotante (`2022-latest`) | Fijar etiqueta concreta + digest vigente (`docker buildx imagetools inspect <imagen:etiqueta>`) |
| `The "X" variable is not set` | Variable opcional vacía | Solo aviso, si la guía de la app dice que es opcional |
| Servidor SQL «no responde» desde Docker | Nombre corto (no resuelve dentro de Docker) o SQL 2012 sin TLS 1.2 | Nombre completo (`SERVIDOR.corp.cmex.canon.com\INSTANCIA`); TLS heredado solo con aceptación explícita y documentada |
| `ca: command not found` | El atajo no se creó en esa VM | Comando completo `docker compose -f … -f …` o crear el alias (DEPLOY de la app) |

## Red, puertos y DNS

| Síntoma | Causa | Solución |
|---|---|---|
| `Add-NetNatStaticMapping … being used by another process` (error 32) | El servidor ya usa ese puerto (80/443 = IIS OpCenter) | Elegir otro puerto |
| La app no abre desde el servidor pero sí desde otra PC | El NAT no hace «hairpin» | Probar siempre desde otra PC |
| La app no abre desde ninguna PC | Falta una de las 3 capas | Revisar NAT (`Get-NetNatStaticMapping`), regla de firewall (perfil **Domain**) y `ufw` de la VM |
| `Add-DnsServerResourceRecordCName` no existe | Falta la herramienta | `Install-WindowsFeature RSAT-DNS-Server` |

## HTTPS

| Síntoma | Causa | Solución |
|---|---|---|
| `openssl req … -ext` da `Use -help for summary` | `openssl req` no acepta `-ext` | `openssl req -in archivo.csr -noout -text \| grep -E 'Subject:\|DNS:'` |
| nginx no arranca tras activar HTTPS (`cannot load certificate key … Permission denied`) | El contenedor no puede leer la llave | `sudo chown -R root:101 /etc/canonapps/tls; sudo chmod 750 …; sudo chmod 640 …/tls.key` (101 = grupo de nginx) |
| `certreq`: `Taken Under Submission` | La plantilla requiere aprobación | Pedir a TI que lo apruebe (RequestId) |
| `CERT_E_UNTRUSTEDCA` en `certutil -TCAInfo` | El **servidor** no tiene la raíz de la CA | No afecta a las PCs de usuarios; revisar que tu PC confíe en la raíz |
| Tras pasar a HTTPS: tablero con `403 Forbidden … Issue 1011`; en logs de Superset `CSRF session token is missing` | La cookie de Superset pasó a `Secure` y la API, que le habla por `http://superset:8088`, dejó de enviarla | Corregido en Central de Analítica (cookie explícita). Lección para cualquier app: con cookies `Secure`, revisar las llamadas internas por HTTP |
| Una app de `canonapps` deja de abrir por HTTP tras visitar otra por HTTPS | HSTS activo en el mismo nombre | No activar HSTS hasta que todo lo del nombre vaya por HTTPS |
| Jenkins: «Parece que la configuración de proxy inverso está mal»; en la consola (F12) `Mixed Content … http://…/testForReverseProxySetup` | La Jenkins URL **guardada** seguía en `http://` | Administrar Jenkins › System › Jenkins URL con `https://` › **Guardar** ([herramientas/jenkins.md](../herramientas/jenkins.md#6-problemas-conocidos)) |
| Cambié el `nginx.conf` montado y nginx sigue con lo viejo, aun tras `docker compose restart` | `sed -i` y los editores reemplazan el archivo; el contenedor sigue viendo el original | `docker compose up -d --force-recreate nginx`; confirmar con `docker compose exec nginx nginx -T \| grep <texto>` |
