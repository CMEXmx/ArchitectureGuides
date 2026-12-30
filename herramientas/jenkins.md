# Jenkins

| | |
|---|---|
| Para qué | Desplegar las apps con un botón («Construir ahora»), con registro de quién y cuándo |
| Dirección | http://jenkins.corp.cmex.canon.com:8090 *(HTTPS pendiente)* |
| Dónde vive | VM `jenkins` · 10.10.0.11 · 4 vCPU · 8 GB · 100 GB · usuario `jenkins-admin` |
| Instalación | `/opt/jenkins/docker-compose.yml` · imagen `jenkins/jenkins:lts-jdk21` · datos en el volumen `jenkins_jenkins_home` |
| Modo | **Despliegue manual.** Sin CI automático (decisión 2026-12-29): una persona decide cuándo sale a producción |

## 1. Cómo funciona

```
Persona ─▶ Jenkins «Construir ahora» ─ssh (llave por app)─▶ VM de la app
                                         authorized_keys: restrict,command="/usr/local/bin/desplegar-<app>",from="10.10.0.11"
                                         → flock · git pull --ff-only · instalador de la app
```

- Jenkins **no tiene acceso a Docker** ni a las bases: solo dispara el script de despliegue de cada VM.
- Cada app tiene **su propia llave**; si se compromete una, no sirve para otra app.
- La llave solo puede ejecutar ese script y solo desde 10.10.0.11.

Registrar una app nueva: [despliegues/01-app-nueva-en-hyper-v.md, sección 14](../despliegues/01-app-nueva-en-hyper-v.md#14-registrar-la-app-en-jenkins-despliegue-con-un-botón).

## 2. Instalación (ya hecha; para reconstruir)

**2.1 VM.** Igual que una app (guía de despliegue, secciones 3–7): VM `jenkins`, 10.10.0.11, `ufw` con SSH desde
`10.10.0.0/24` y `8090/tcp`, Docker instalado.

**2.2 Contenedor** (VM jenkins):
```bash
sudo mkdir -p /opt/jenkins && sudo chown "$USER": /opt/jenkins && cat > /opt/jenkins/docker-compose.yml <<'EOF'
services:
  jenkins:
    image: jenkins/jenkins:lts-jdk21
    container_name: jenkins
    restart: unless-stopped
    ports:
      - "8090:8080"
    volumes:
      - jenkins_home:/var/jenkins_home
volumes:
  jenkins_home:
EOF
```
```bash
cd /opt/jenkins && docker compose up -d
```
```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```
Esa contraseña inicial **no se pega en ningún chat**: solo se usa en el paso 2.4.

- Todo (configuración, jobs, llaves) vive en el volumen: sobrevive a reinicios y actualizaciones.
- **No** se publica el puerto 50000 (agentes remotos): Jenkins corre todo en su propia VM.
- **No** se monta `/var/run/docker.sock`: daría a Jenkins control total de la VM.

**2.3 Puerto y nombre** (servidor, PowerShell admin):
```powershell
Add-NetNatStaticMapping -NatName NATRed -Protocol TCP -ExternalIPAddress 0.0.0.0 -ExternalPort 8090 -InternalIPAddress 10.10.0.11 -InternalPort 8090
New-NetFirewallRule -DisplayName 'Jenkins 8090' -Direction Inbound -Protocol TCP -LocalPort 8090 -Action Allow -Profile Domain
Add-DnsServerResourceRecordCName -ComputerName 192.168.3.164 -ZoneName 'corp.cmex.canon.com' -Name 'jenkins' -HostNameAlias 'canonapps.corp.cmex.canon.com'
```

**2.4 Primer acceso** (navegador, http://jenkins.corp.cmex.canon.com:8090):
1. **Unlock Jenkins**: la contraseña inicial.
2. **Install suggested plugins** (tarda unos minutos).
3. **Create First Admin User**: **no** uses `admin`; usa tu número de empleado. Contraseña al gestor.
4. **Instance Configuration**: URL `http://jenkins.corp.cmex.canon.com:8090/` › Save and Finish.

**2.5 Seguridad** (Administrar Jenkins › Security):
- **«Allow users to sign up»** desmarcado: nadie se crea cuenta solo.
- Autorización: *Logged-in users can do anything* mientras sean pocos; con más personas, permisos por usuario
  (Matrix) o login con el Directorio Activo.
- Usuarios **nominales** (uno por persona); no compartir el admin.

Comprobar desde tu PC: sin sesión, `http://jenkins.corp.cmex.canon.com:8090/` responde **403** y `/signup` **404**.

## 3. Operación

| Tarea | Cómo |
|---|---|
| Desplegar | Job de la app › **Construir ahora** › #N › **Salida de consola** → `Finished: SUCCESS` |
| Ver si está vivo | VM: `docker ps --format '{{.Names}} {{.Status}}'` → `jenkins Up` |
| Reiniciar | VM: `cd /opt/jenkins && docker compose restart` |
| Ver logs | VM: `docker logs --tail=100 jenkins` |
| Llaves de despliegue | VM: `docker exec jenkins ls /var/jenkins_home/.ssh` |

## 4. Mantenimiento mensual

Jenkins y sus plugins publican avisos de seguridad seguido: un Jenkins viejo es una puerta conocida.

1. **Respaldo** (VM jenkins):
   ```bash
   docker run --rm -v jenkins_jenkins_home:/data:ro -v /opt/jenkins/respaldos:/b alpine tar czf /b/jenkins_home-$(date +%F).tgz -C /data .
   ```
2. **Imagen nueva:** `cd /opt/jenkins && docker compose pull && docker compose up -d`
3. **Plugins:** Administrar Jenkins › Plugins › **Updates** › seleccionar todos › Update › marcar *Restart when
   installation is complete*.
4. Administrar Jenkins sin avisos de seguridad en rojo y un **Construir ahora** en verde.

*Revertir una actualización:* `docker compose down`, restaurar el `.tgz` en el volumen y fijar en el compose la
versión anterior (`image: jenkins/jenkins:<versión>-jdk21`).

## 5. Respaldo

| Qué | Dónde | Cuándo |
|---|---|---|
| Volumen completo (config, jobs, **llaves de despliegue**) | `/opt/jenkins/respaldos/jenkins_home-AAAA-MM-DD.tgz` (root, 700), 8 semanas | Domingo 03:00 (`/etc/cron.d/respaldo-jenkins`) |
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

## 6. Pendientes

- **HTTPS**: certificado de la CA interna para `jenkins.corp.cmex.canon.com` (mismo procedimiento que las apps) y un
  nginx delante. Al tenerlo, se puede activar HSTS en las apps de `canonapps`.
- Ocultar la cabecera `X-Jenkins` (versión visible).
