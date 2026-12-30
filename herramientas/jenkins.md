# Jenkins

| | |
|---|---|
| Para qué | Desplegar las apps con un botón («Construir ahora»), con registro de quién y cuándo |
| Dirección | **https://jenkins.corp.cmex.canon.com:8090** (HTTPS desde 2026-12-30; `http://` redirige a `https://`) |
| Dónde vive | VM `jenkins` · 10.10.0.11 · 4 vCPU · 8 GB · 100 GB · usuario `jenkins-admin` |
| Instalación | `/opt/jenkins/` → `docker-compose.yml` + `nginx.conf` · imagen `jenkins/jenkins:lts-jdk21` · datos en el volumen `jenkins_jenkins_home` |
| Certificado | `/etc/canonapps/tls/` (CA interna, `CN=jenkins.corp.cmex.canon.com`), vence **diciembre 2028** ([04-tls-certificados.md](../infraestructura/04-tls-certificados.md)) |
| Modo | **Despliegue manual.** Sin CI automático (decisión 2026-12-29): una persona decide cuándo sale a producción |

## 1. Cómo funciona

```
Navegador ─https :8090─▶ jenkins-nginx (TLS) ─http, red interna─▶ jenkins :8080 (sin puerto publicado)

Persona ─▶ Jenkins «Construir ahora» ─ssh (llave por app)─▶ VM de la app
                                         authorized_keys: restrict,command="/usr/local/bin/desplegar-<app>",from="10.10.0.11"
                                         → flock · git pull --ff-only · instalador de la app
```

- Jenkins **no publica puertos**: solo se llega a él a través de `jenkins-nginx`, que termina el HTTPS.
- Jenkins **no tiene acceso a Docker** ni a las bases: solo dispara el script de despliegue de cada VM.
- Cada app tiene **su propia llave**; si se compromete una, no sirve para otra app.
- La llave solo puede ejecutar ese script y solo desde 10.10.0.11.

Registrar una app nueva: [despliegues/01-app-nueva-en-hyper-v.md, sección 14](../despliegues/01-app-nueva-en-hyper-v.md#14-registrar-la-app-en-jenkins-despliegue-con-un-botón).

## 2. Instalación (ya hecha; para reconstruir)

**2.1 VM.** Igual que una app (guía de despliegue, secciones 3–7): VM `jenkins`, 10.10.0.11, `ufw` con SSH desde
`10.10.0.0/24` y `8090/tcp`, Docker instalado.

**2.2 Certificado.** Antes de levantar nada, emite el certificado de `jenkins.corp.cmex.canon.com` con la CA interna
y déjalo en `/etc/canonapps/tls/` (guía de despliegue, [sección 13](../despliegues/01-app-nueva-en-hyper-v.md#13-https-con-la-ca-interna)).
Sin certificado, `jenkins-nginx` no arranca.

**2.3 nginx** (VM jenkins). Encabezados según la documentación oficial de Jenkins para proxys inversos:
```bash
sudo mkdir -p /opt/jenkins && sudo chown "$USER": /opt/jenkins && cat > /opt/jenkins/nginx.conf <<'EOF'
pid /tmp/nginx.pid;
events {}
http {
    server_tokens off;
    resolver 127.0.0.11 valid=5s ipv6=off;
    map $http_upgrade $connection_upgrade { default upgrade; '' ''; }
    server {
        listen 8090 ssl;
        ssl_certificate     /etc/nginx/tls/tls.crt;
        ssl_certificate_key /etc/nginx/tls/tls.key;
        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_prefer_server_ciphers off;
        ssl_session_cache shared:TLS:10m;
        ssl_session_timeout 1d;
        ssl_session_tickets off;
        error_page 497 =301 https://$http_host$request_uri;
        ignore_invalid_headers off;
        client_max_body_size 10m;
        add_header X-Content-Type-Options "nosniff" always;
        location / {
            set $jenkins http://jenkins:8080;
            proxy_pass $jenkins;
            proxy_http_version 1.1;
            proxy_set_header Connection $connection_upgrade;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Host $http_host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_set_header X-Forwarded-Host $host;
            proxy_set_header X-Forwarded-Port $server_port;
            proxy_max_temp_file_size 0;
            proxy_request_buffering off;
            proxy_read_timeout 90;
            proxy_hide_header X-Jenkins;
            proxy_hide_header X-Jenkins-Session;
            proxy_hide_header X-Hudson;
            proxy_hide_header X-Hudson-Theme;
            proxy_hide_header X-Instance-Identity;
            proxy_hide_header X-SSH-Endpoint;
        }
    }
}
EOF
```

| Línea | Por qué |
|---|---|
| `listen 8090 ssl` + `error_page 497` | HTTPS y HTTP en el mismo puerto: quien entra con `http://` se redirige a `https://` |
| `X-Forwarded-Proto/Host/Port` | Jenkins arma sus enlaces y redirecciones con `https` y el puerto 8090. Sin ellos sale el aviso «configuración de proxy inverso está mal» |
| `Connection`/`Upgrade` | WebSockets (consola en vivo) |
| `resolver` + `set $jenkins` | nginx arranca aunque Jenkins todavía no esté listo |
| `proxy_hide_header …` | No anunciar la versión de Jenkins |
| `server_tokens off` | No anunciar la versión de nginx |

**2.4 Contenedores** (VM jenkins):
```bash
cat > /opt/jenkins/docker-compose.yml <<'EOF'
services:
  jenkins:
    image: jenkins/jenkins:lts-jdk21
    container_name: jenkins
    restart: unless-stopped
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    volumes:
      - jenkins_home:/var/jenkins_home
  nginx:
    image: nginx:1.30.8@sha256:755983e0e0e568e4c86297cc91485d7a6f9fb73e42d8a19cdba3eac9e8b8cfc9
    container_name: jenkins-nginx
    restart: unless-stopped
    user: "101:101"
    read_only: true
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    tmpfs: [/tmp, "/var/cache/nginx:uid=101,gid=101"]
    ports:
      - "8090:8090"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - /etc/canonapps/tls:/etc/nginx/tls:ro
    depends_on:
      - jenkins
volumes:
  jenkins_home:
EOF
```
```bash
cd /opt/jenkins && docker compose config -q && docker compose run --rm --no-deps nginx nginx -t && docker compose up -d
```
```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```
Esa contraseña inicial **no se pega en ningún chat**: solo se usa en el paso 2.6.

- Todo (configuración, jobs, llaves) vive en el volumen: sobrevive a reinicios y actualizaciones.
- **No** se publica el puerto 50000 (agentes remotos): Jenkins corre todo en su propia VM.
- **No** se monta `/var/run/docker.sock`: daría a Jenkins control total de la VM.
- Ambos contenedores sin capacidades de Linux (`cap_drop: [ALL]`) ni escalamiento de privilegios; nginx además con
  disco de solo lectura y usuario 101.

**2.5 Puerto y nombre** (servidor, PowerShell admin):
```powershell
Add-NetNatStaticMapping -NatName NATRed -Protocol TCP -ExternalIPAddress 0.0.0.0 -ExternalPort 8090 -InternalIPAddress 10.10.0.11 -InternalPort 8090
New-NetFirewallRule -DisplayName 'Jenkins 8090' -Direction Inbound -Protocol TCP -LocalPort 8090 -Action Allow -Profile Domain
Add-DnsServerResourceRecordCName -ComputerName 192.168.3.164 -ZoneName 'corp.cmex.canon.com' -Name 'jenkins' -HostNameAlias 'canonapps.corp.cmex.canon.com'
```

**2.6 Primer acceso** (navegador, https://jenkins.corp.cmex.canon.com:8090):
1. **Unlock Jenkins**: la contraseña inicial.
2. **Install suggested plugins** (tarda unos minutos).
3. **Create First Admin User**: **no** uses `admin`; usa tu número de empleado. Contraseña al gestor.
4. **Instance Configuration**: URL `https://jenkins.corp.cmex.canon.com:8090/` › **Save and Finish**.

**2.7 Seguridad** (Administrar Jenkins):
- **Security** › «Allow users to sign up» desmarcado: nadie se crea cuenta solo.
- **Security** › Autorización: *Logged-in users can do anything* mientras sean pocos; con más personas, permisos por
  usuario (Matrix) o login con el Directorio Activo.
- **System** › **Usage Statistics** desmarcado: Jenkins no envía estadísticas de uso a internet.
- Usuarios **nominales** (uno por persona); no compartir el admin.

**2.8 Comprobar** (desde tu PC):
```powershell
curl.exe -s -o NUL -w "%{http_code}`n" https://jenkins.corp.cmex.canon.com:8090/
curl.exe -s -o NUL -w "%{http_code} -> %{redirect_url}`n" http://jenkins.corp.cmex.canon.com:8090/
curl.exe -sI https://jenkins.corp.cmex.canon.com:8090/login | Select-String 'Server|X-Jenkins|X-Hudson'
```
1. Sin sesión, la primera da **403**.
2. La segunda da `301 -> https://…`.
3. La tercera muestra solo `Server: nginx`.
4. En **Administrar Jenkins** no aparece el aviso del proxy inverso.

## 3. Operación

| Tarea | Cómo |
|---|---|
| Desplegar | Job de la app › **Construir ahora** › #N › **Salida de consola** → `Finished: SUCCESS` |
| Ver si está vivo | VM: `docker ps --format '{{.Names}} {{.Status}}'` → `jenkins Up` y `jenkins-nginx Up` |
| Reiniciar Jenkins | VM: `cd /opt/jenkins && docker compose restart jenkins` |
| Cambiar `nginx.conf` | Respaldo (`cp -p nginx.conf nginx.conf.antes-<motivo>`), editar, `docker compose run --rm --no-deps nginx nginx -t` y **`docker compose up -d --force-recreate nginx`** (ver nota) |
| Ver logs | VM: `docker logs --tail=100 jenkins` · `docker logs --tail=100 jenkins-nginx` |
| Llaves de despliegue | VM: `docker exec jenkins ls /var/jenkins_home/.ssh` |
| Renovar el certificado | [04-tls-certificados.md, sección 4](../infraestructura/04-tls-certificados.md#4-renovar). Al final, `docker compose up -d --force-recreate nginx` |

> **Nota: `restart` no basta para cambios en `nginx.conf`.** El archivo se monta suelto en el contenedor. Editores y
> `sed -i` escriben un archivo **nuevo** en su lugar, y el contenedor sigue viendo el viejo aunque se reinicie con
> `docker compose restart`. Hay que **recrearlo** con `up -d --force-recreate nginx`. Para confirmar qué
> configuración está leyendo: `docker compose exec nginx nginx -T | grep <texto>`.

## 4. Mantenimiento mensual

Jenkins y sus plugins publican avisos de seguridad seguido: un Jenkins viejo es una puerta conocida.

1. **Respaldo** (VM jenkins):
   ```bash
   docker run --rm -v jenkins_jenkins_home:/data:ro -v /opt/jenkins/respaldos:/b alpine tar czf /b/jenkins_home-$(date +%F).tgz -C /data .
   ```
2. **Imagen nueva:** `cd /opt/jenkins && docker compose pull jenkins && docker compose up -d`
3. **Plugins:** Administrar Jenkins › Plugins › **Updates** › seleccionar todos › Update › marcar *Restart when
   installation is complete*.
4. Administrar Jenkins sin avisos de seguridad en rojo y un **Construir ahora** en verde.

El nginx va fijo por digest. Se actualiza igual que en las apps: [03-estandar-nginx.md](../infraestructura/03-estandar-nginx.md).

*Revertir una actualización:* `docker compose down`, restaurar el `.tgz` en el volumen y fijar en el compose la
versión anterior (`image: jenkins/jenkins:<versión>-jdk21`).

## 5. Respaldo

| Qué | Dónde | Cuándo |
|---|---|---|
| Volumen completo (config, jobs, **llaves de despliegue**) | `/opt/jenkins/respaldos/jenkins_home-AAAA-MM-DD.tgz` (root, 700), 8 semanas | Domingo 03:00 (`/etc/cron.d/respaldo-jenkins`) |
| `docker-compose.yml`, `nginx.conf` y certificado | Disco de la VM (Arcserve) y este documento | Diario 21:00 |
| Disco de la VM | Arcserve → `\\SIS-2171` | Diario 21:00 |

Línea de `/etc/cron.d/respaldo-jenkins` (las llaves `{ … }` hacen que el log registre también los errores del `tar`):
```
0 3 * * 0 root { docker run --rm -v jenkins_jenkins_home:/data:ro -v /opt/jenkins/respaldos:/b alpine tar czf /b/jenkins_home-$(date +\%F).tgz -C /data . && find /opt/jenkins/respaldos -name "jenkins_home-*.tgz" -mtime +56 -delete; } >> /var/log/respaldo-jenkins.log 2>&1
```
El respaldo **contiene las llaves de despliegue**: trátalo como secreto.

**Restaurar** (VM jenkins):
```bash
cd /opt/jenkins && docker compose down
docker run --rm -v jenkins_jenkins_home:/data -v /opt/jenkins/respaldos:/b alpine sh -c 'rm -rf /data/* /data/.[!.]* 2>/dev/null; tar xzf /b/jenkins_home-AAAA-MM-DD.tgz -C /data'
docker compose up -d
```

## 6. Problemas conocidos

| Síntoma | Causa | Solución |
|---|---|---|
| «Parece que la configuración de proxy inverso está mal» | La Jenkins URL **guardada** sigue en `http://`; el formulario puede mostrar `https` sin haberlo guardado | Administrar Jenkins › System › Jenkins URL `https://jenkins.corp.cmex.canon.com:8090/` › **Guardar** (al final de la página). Comprobar: `docker compose exec jenkins grep jenkinsUrl /var/jenkins_home/jenkins.model.JenkinsLocationConfiguration.xml` |
| Consola del navegador: `Mixed Content … http://jenkins…/testForReverseProxySetup` | La misma causa | La misma solución |
| Cambié `nginx.conf` y no se aplica | `restart` no recarga un archivo reemplazado | `docker compose up -d --force-recreate nginx` |
| `jenkins-nginx` no arranca: `cannot load certificate` | Falta el certificado o tiene permisos que el usuario 101 no puede leer | `/etc/canonapps/tls` 750 `root:101`, `tls.key` 640 y `tls.crt` 644 |
| `curl` a `…/ReverseProxySetupMonitor/test` da 403 | Esa prueba exige sesión iniciada | Hacerla desde el navegador (F12 › Red) |

## 7. Pendientes

- Cambiar la dirección de correo del administrador (`nobody@nowhere`) por un buzón del equipo, si Jenkins va a
  enviar correos.
