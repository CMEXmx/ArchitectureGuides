# Desplegar una app nueva en el servidor Windows (Hyper-V)

| | |
|---|---|
| Para quién | Quien publique una app interna en el servidor de aplicaciones «canonapps» |
| Qué resuelve | De cero a producción: VM Linux en Hyper-V, Docker, código, puertos, firewall, DNS, HTTPS, Jenkins y respaldos |
| Basada en | Los despliegues reales de Central de Analítica y Jenkins (diciembre 2026), con los errores que salieron |
| Tiempo | 3–4 horas la primera vez; ~1 hora con práctica |

> Cada comando dice **dónde** se corre. Lee la sección 0 antes de empezar.

---

## 0. Antes de empezar

### 0.1 Dónde estás (fíjate en el prompt)

| Ves | Estás en | Ahí se corren |
|---|---|---|
| `C:\Users\…>` | CMD de Windows | Nada de esta guía: escribe `powershell` |
| `PS C:\Users\…>` | **PowerShell del servidor** (por escritorio remoto) | Hyper-V, NAT, firewall, DNS, `certreq`, `scp`, `ssh` |
| `usuario@vm:~$` | **Linux dentro de la VM** (por `ssh` desde el servidor) | `sudo`, `apt`, `docker`, `ufw`, `openssl` |
| Navegador | Tu PC | Jenkins, GitHub, comprobar la app |

PowerShell **de administrador**: clic derecho en PowerShell › *Run as administrator*. Lo necesitan Hyper-V, NAT,
firewall y DNS.

### 0.2 Reglas de oro

1. **Una app = una VM.** Si una se traba, se llena o se actualiza, no tumba a las demás.
2. **Nunca uses una VM en producción para probar** (hoy: `central-analitica` y `jenkins`).
3. **Nunca apagues una VM con «Turn Off»** ni la fuerces; para cerrar la consola, la **X** de la ventana.
4. **Contraseñas nunca en chats, correos ni capturas.** Van en el gestor de contraseñas.
5. **Pega un comando a la vez** en SSH. Bloques largos: guárdalos primero en un archivo
   (`cat > archivo <<'EOF' … EOF`) y luego ejecútalo.
6. **Antes de cambiar algo, ten escrito cómo regresarlo.** Cada paso de esta guía trae su «Revertir».
7. **Todo lo que crees se anota en el inventario** el mismo día: VM, IP, puerto, regla, DNS, llave, certificado.
8. **Prueba desde otra PC.** El NAT del servidor no funciona hacia sí mismo («hairpin»).

### 0.3 Cómo está montado hoy

```
Red corporativa 192.168.3.0/24 (sin salida a internet de entrada)
  DNS (192.168.3.164): canonapps → 192.168.3.83 · analitica, jenkins, grafana → CNAME canonapps
                                        │
SIS-3007 · 192.168.3.83 · Dell PowerEdge T550 · Windows Server 2022 · 16 hilos · 63 GB RAM
  · IIS «TSO OpCenter» en 80/443 (preexistente, NO es nuestro: no usar esos puertos)
  · Hyper-V: switch interno NATSwitch · red NAT «NATRed» 10.10.0.0/24 · puerta 10.10.0.1
  · Discos: C: sistema · H: 1.7 TB → H:\HyperV\VMs (VMs) y H:\HyperV\ISO (instaladores)
  · Arcserve UDP: respalda C: y H: cada noche a \\SIS-2171
        │ NAT por puerto
        ├─ :8086, :8087 → 10.10.0.10  VM central-analitica (6 vCPU · 16 GB · 200 GB)
        ├─ :8090        → 10.10.0.11  VM jenkins          (4 vCPU · 8 GB · 100 GB)
        └─ :8089        → 10.10.0.12  VM observabilidad   (2 vCPU · 6 GB · 100 GB)
```

**Asignaciones** (actualízalas al crear una app):

| IP | VM | Puertos externos | Nombre |
|---|---|---|---|
| 10.10.0.1 | (servidor, puerta del NAT) | — | — |
| 10.10.0.10 | central-analitica | 8086 (app), 8087 (Superset) | analitica.corp.cmex.canon.com |
| 10.10.0.11 | jenkins | 8090 | jenkins.corp.cmex.canon.com |
| 10.10.0.12 | observabilidad | 8089 (Grafana) | grafana.corp.cmex.canon.com |
| 10.10.0.13 | *reservada: Business Trip* | *8088* | *viajes* |

**Puertos ocupados en el servidor — no usar:** 80, 443, 135, 139, 445, 2179, 3389, 5985, 47001 y los de la tabla.

---

## 1. Preparar el servidor (una sola vez — ya hecho)

> Ya está hecho en SIS-3007. Queda escrito para reconstruir el servidor o montar otro igual.
> Servidor, **PowerShell admin**.

**1.1 Hyper-V instalado.** Si dice *Available*, instalarlo **reinicia el servidor**: avisa antes.
```powershell
Get-WindowsFeature Hyper-V, Hyper-V-PowerShell | ft Name, InstallState -Auto
Install-WindowsFeature Hyper-V -IncludeManagementTools -Restart     # solo si no estaba
```

**1.2 Carpetas e instalador de Ubuntu verificado.**
```powershell
New-Item -ItemType Directory -Force H:\HyperV\ISO, H:\HyperV\VMs | Out-Null
$iso = 'ubuntu-24.04.5-live-server-amd64.iso'
curl.exe -L -o "H:\HyperV\ISO\$iso" "https://releases.ubuntu.com/24.04/$iso"
curl.exe -s -o H:\HyperV\ISO\SHA256SUMS https://releases.ubuntu.com/24.04/SHA256SUMS
"Esperado: " + ((Get-Content H:\HyperV\ISO\SHA256SUMS | ? { $_ -like "*$iso" }) -split ' ')[0]
"Real:     " + (Get-FileHash "H:\HyperV\ISO\$iso" -Algorithm SHA256).Hash.ToLower()
```
Las dos líneas deben ser **iguales**. Si no, borra el ISO y bájalo otra vez.

**1.3 Red interna con NAT.** No toca la tarjeta física: el escritorio remoto no se cae. Windows admite **una sola
red NAT** por servidor: si `Get-NetNat` ya muestra una, úsala.
```powershell
Get-NetNat                                                          # debe salir vacío
New-VMSwitch -Name 'NATSwitch' -SwitchType Internal | Out-Null
New-NetIPAddress -IPAddress 10.10.0.1 -PrefixLength 24 -InterfaceAlias 'vEthernet (NATSwitch)' | Out-Null
New-NetNat -Name 'NATRed' -InternalIPInterfaceAddressPrefix 10.10.0.0/24 | Out-Null
Get-VMSwitch | ft Name, SwitchType -Auto; Get-NetNat | ft Name, InternalIPInterfaceAddressPrefix -Auto
```
*Revertir:* `Remove-NetNat NATRed; Remove-VMSwitch NATSwitch` (solo si no hay VMs conectadas).

**1.4 Herramienta para crear registros DNS** (sin reinicio):
```powershell
Install-WindowsFeature RSAT-DNS-Server
```

**1.5 Endurecimiento del servidor** (ya aplicado; revisar con el anexo A):
```powershell
Set-SmbServerConfiguration -RequireSecuritySignature $true -Force   # firma SMB obligatoria
Get-SmbServerConfiguration | fl EnableSMB1Protocol, RequireSecuritySignature   # False / True
```
*Revertir la firma SMB:* `Set-SmbServerConfiguration -RequireSecuritySignature $false -Force`.

**1.6 Llave SSH de administración** (una por persona, en su perfil del servidor). Ponle **frase de paso** y
guárdala en el gestor:
```powershell
ssh-keygen -t ed25519 -C "admin-canonapps-<tu usuario>"
```

---

## 2. Decide y pide (antes de tocar nada)

| Dato | Ejemplo | Cómo elegirlo |
|---|---|---|
| Nombre de la VM | `viajes` | Corto, minúsculas, sin espacios |
| IP interna | `10.10.0.13` | La siguiente libre de la tabla 0.3 |
| vCPU / RAM / disco | 4 / 8 GB / 100 GB | Requisitos de la app. El servidor tiene 63 GB; deja ≥ 16 GB libres para Windows |
| Puerto externo | `8088` | Libre en el servidor (tabla 0.3) |
| Puerto interno | `80` | Donde escucha el nginx de la app **dentro** de la VM |
| Nombre DNS | `viajes.corp.cmex.canon.com` | CNAME hacia `canonapps` |
| Usuario de la VM | `viajes-admin` | `<vm>-admin` |
| Carpeta de la app | `/srv/bt` o `/opt/<app>` | La que pida el `DEPLOY.md` de la app |
| Repositorio | `CMEXmx/BusinessTrip` | Necesitas ser admin del repo (para la deploy key) |
| `.env` de producción | `.env.produccion` | Llenado y revisado **antes** |
| Bases y servicios externos | SQL corporativo, Employee, SMTP | Cuentas creadas por el DBA o TI y salida de red comprobada |

Comprobar que el puerto está libre (servidor, PowerShell admin). **No debe salir nada:**
```powershell
Get-NetTCPConnection -LocalPort 8088 -State Listen -ErrorAction SilentlyContinue
Get-NetNatStaticMapping -NatName NATRed | ? ExternalPort -eq 8088
```

---

## 3. Crear la VM (servidor, PowerShell admin)

```powershell
$vm  = 'viajes'                                   # ← nombre
$ram = 8GB; $cpu = 4; $disco = 100GB              # ← tamaños
$dir = 'H:\HyperV\VMs'
$iso = 'H:\HyperV\ISO\ubuntu-24.04.5-live-server-amd64.iso'
New-VM -Name $vm -Generation 2 -MemoryStartupBytes $ram -Path $dir -NewVHDPath "$dir\$vm\$vm.vhdx" -NewVHDSizeBytes $disco -SwitchName 'NATSwitch' | Out-Null
Set-VM -Name $vm -ProcessorCount $cpu -StaticMemory -AutomaticCheckpointsEnabled $false -AutomaticStartAction Start -AutomaticStopAction ShutDown
Add-VMDvdDrive -VMName $vm -Path $iso
Set-VMFirmware -VMName $vm -SecureBootTemplate MicrosoftUEFICertificateAuthority -FirstBootDevice (Get-VMDvdDrive -VMName $vm)
Start-VM $vm
vmconnect.exe localhost $vm
```

| Opción | Por qué |
|---|---|
| Generación 2 + plantilla `MicrosoftUEFICertificateAuthority` | Arranque seguro con Linux; sin la plantilla Ubuntu no arranca |
| `-StaticMemory` | La memoria dinámica le sienta mal a bases de datos en contenedor |
| Sin checkpoints automáticos | No llenan H: con discos diferenciales |
| `AutomaticStartAction Start` / `StopAction ShutDown` | Arranca sola con el servidor y se apaga en orden |

*Revertir (VM recién creada y vacía):* `Stop-VM viajes -Force; Remove-VM viajes -Force; Remove-Item H:\HyperV\VMs\viajes -Recurse`.

---

## 4. Instalar Ubuntu (consola de la VM)

Sin mouse: flechas, **Tab**, **Espacio** para marcar, **Enter**.

| Pantalla | Qué elegir |
|---|---|
| GRUB | **Try or Install Ubuntu Server** |
| Language | English |
| Installer update | Continue without updating |
| Keyboard | Spanish › Spanish (Latin American). La `/` sale con **Shift+7** o el teclado numérico |
| Type | Ubuntu Server (no *minimized*) |
| **Network** | eth0 › Edit IPv4 › **Manual**: Subnet `10.10.0.0/24` · Address `10.10.0.13` · Gateway `10.10.0.1` · Name servers `192.168.3.164,192.168.3.183` · Search domains `corp.cmex.canon.com` |
| Proxy | Vacío |
| Mirror | Esperar a que pase la prueba |
| **Storage** | Use entire disk + LVM. En *USED DEVICES*: **ubuntu-lv › Edit › tamaño máximo** (si no, usa solo la mitad del disco) |
| **Profile** | Server name `viajes` · usuario `viajes-admin` · contraseña al gestor. **Anota el usuario antes de *Done*** |
| Ubuntu Pro | Skip |
| SSH | ✅ **Install OpenSSH server** |
| Featured snaps | **Ninguno** (Docker se instala del repositorio oficial, no como snap) |

Cuando aparezca **«Reboot Now»**, *antes* de presionarlo, en el servidor:
```powershell
Get-VMDvdDrive -VMName viajes | Set-VMDvdDrive -Path $null
```
Luego **Reboot Now**. Al ver `viajes login:` espera **2 minutos** sin tocar nada (genera las llaves de SSH).

Si olvidaste extender el disco en *Storage*, se arregla después sin reinstalar (sección 6, paso 4).

---

## 5. Primer acceso y llave de administración

**5.1 Entrar** (servidor, PowerShell):
```powershell
ssh-keygen -R 10.10.0.13                 # por si la IP ya se usó antes
ssh viajes-admin@10.10.0.13              # «yes» a la huella la primera vez
```
Para pegar en esa ventana: clic derecho (o Ctrl+Shift+V en Windows Terminal).

**5.2 Dar de alta tu llave** (servidor, PowerShell; pide la contraseña de la VM por última vez):
```powershell
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub | ssh viajes-admin@10.10.0.13 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
ssh viajes-admin@10.10.0.13 "echo OK"    # ahora pide la FRASE DE PASO de tu llave, no la contraseña
```

---

## 6. Dejar la VM segura (dentro de la VM)

**6.1 Actualizar** (las actualizaciones automáticas de seguridad vienen activas en Ubuntu Server):
```bash
sudo apt-get update && sudo DEBIAN_FRONTEND=noninteractive apt-get -y upgrade
systemctl is-enabled unattended-upgrades          # enabled
```

**6.2 Firewall `ufw`.** Uno por uno. SSH **solo** desde la red interna (servidor y Jenkins); el puerto de la app
abierto. Cambia `80` por el puerto interno de tu app:
```bash
sudo ufw default deny incoming
```
```bash
sudo ufw default allow outgoing
```
```bash
sudo ufw allow from 10.10.0.0/24 to any port 22 proto tcp
```
```bash
sudo ufw allow 80/tcp
```
```bash
sudo ufw show added                               # deben estar las dos reglas
```
```bash
sudo ufw --force enable && sudo ufw status verbose
```
Sin cerrar esa sesión, abre **otra** ventana en el servidor y entra con `ssh viajes-admin@10.10.0.13`: debe entrar.

> Los puertos que publica Docker **no pasan por ufw** (Docker pone sus propias reglas). ufw protege SSH y cualquier
> cosa instalada fuera de Docker. Por eso, además, en el compose **solo nginx publica puerto** (estándar Docker).

*Revertir:* `sudo ufw disable`. Si te quedas sin SSH, entra por la consola de Hyper-V.

**6.3 SSH solo con llave** (opcional hoy; recomendado). Solo **después** de comprobar el paso 5.2:
```bash
printf 'PasswordAuthentication no\nKbdInteractiveAuthentication no\nPermitRootLogin no\nX11Forwarding no\n' | sudo tee /etc/ssh/sshd_config.d/00-endurecimiento.conf
```
```bash
sudo sshd -t && sudo systemctl reload ssh
```
```bash
sudo sshd -T | grep -Ei 'passwordauth|kbdinteractive|permitrootlogin|x11forwarding'   # las 4 en «no»
```
Desde el servidor: `ssh -o PubkeyAuthentication=no viajes-admin@10.10.0.13` debe dar `Permission denied (publickey)`.
El archivo empieza en `00-` para leerse antes que `50-cloud-init.conf` (que trae `PasswordAuthentication yes`).
La consola de Hyper-V sigue aceptando contraseña.
*Revertir:* `sudo rm /etc/ssh/sshd_config.d/00-endurecimiento.conf && sudo systemctl reload ssh`.

**6.4 Disco completo** (solo si en el paso 4 no se extendió; en caliente, sin reiniciar):
```bash
sudo vgs                                          # VFree debe mostrar espacio libre
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
df -h /
```

---

## 7. Docker (dentro de la VM)

Del repositorio oficial de Docker. Se guarda como script porque `apt` se «come» las líneas pegadas:
```bash
cat > ~/instalar-docker.sh <<'EOF'
#!/bin/bash
set -e
sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y ca-certificates curl git
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker "$USER"
sudo docker run --rm hello-world | grep Hello
docker compose version
EOF
bash ~/instalar-docker.sh
```
Luego **`exit` y vuelve a entrar** (el grupo `docker` aplica en una sesión nueva). `groups` debe mostrar `docker`.

---

## 8. Código desde GitHub (dentro de la VM)

La red bloquea el puerto 22 hacia internet: GitHub se usa por **`ssh.github.com:443`**, con una **deploy key de
solo lectura** para un solo repositorio.

```bash
ssh-keygen -t ed25519 -C "deploy viajes" -f ~/.ssh/github_app -N ""
cat > ~/.ssh/config <<'EOF'
Host github.com
  Hostname ssh.github.com
  Port 443
  User git
  IdentityFile ~/.ssh/github_app
  IdentitiesOnly yes
EOF
chmod 600 ~/.ssh/config
cat ~/.ssh/github_app.pub
```

En GitHub: repo › **Settings › Deploy keys › Add deploy key** › título `VM viajes (canonapps)` › pegar la llave ›
**sin** marcar *Allow write access* › Add key.

```bash
ssh -T git@github.com                             # «Hi CMEXmx/BusinessTrip! …» (yes la primera vez)
sudo mkdir -p /srv/bt && sudo chown "$USER": /srv/bt
git clone git@github.com:CMEXmx/BusinessTrip.git /srv/bt
```
*Revertir:* borrar la deploy key en GitHub y `rm ~/.ssh/github_app*`.

---

## 9. Configuración `.env` — copiar el archivo, no pegar el texto

Pegar un `.env` por consola mete espacios y cortes. Se copia el archivo:

1. Copia `.env.produccion` de tu PC al **escritorio del servidor** (Ctrl+C / Ctrl+V por escritorio remoto).
2. Servidor (PowerShell):
   ```powershell
   scp "$HOME\Desktop\.env.produccion" viajes-admin@10.10.0.13:/srv/bt/.env
   Remove-Item "$HOME\Desktop\.env.produccion"
   ```
3. VM:
   ```bash
   cd /srv/bt && chmod 600 .env && sed -i 's/\r$//' .env
   grep -c . .env                                 # mismo número de líneas que el original
   grep -nE '^[A-Z_]+= ' .env                     # NO debe salir nada (espacio después del «=»)
   ```
4. Ajusta direcciones y puertos a lo decidido en la sección 2 (`nano .env`). Las direcciones públicas de la app
   usan el **nombre DNS**, no la IP.

---

## 10. Instalar la app (dentro de la VM)

Sigue el `DEPLOY.md` **de la app**: cada una trae su instalador y sus comprobaciones. Si tiene prueba en seco
(como `bash instalar.sh revisar`), córrela primero. Debe terminar sin `[ALTO]` y con los contenedores `Up`/`healthy`:
```bash
docker compose ps
```

---

## 11. Publicar el puerto (servidor, PowerShell admin)

Son **tres capas**; las tres deben coincidir:

| Capa | Dónde | Qué abre |
|---|---|---|
| NAT | Servidor | `192.168.3.83:<externo>` → `<IP VM>:<interno>` |
| Firewall de Windows | Servidor | `<externo>` solo en perfil **Domain** (la red corporativa) |
| ufw | VM | `<interno>` (sección 6.2) |

```powershell
Add-NetNatStaticMapping -NatName NATRed -Protocol TCP -ExternalIPAddress 0.0.0.0 -ExternalPort 8088 -InternalIPAddress 10.10.0.13 -InternalPort 80
New-NetFirewallRule -DisplayName 'Viajes 8088' -Direction Inbound -Protocol TCP -LocalPort 8088 -Action Allow -Profile Domain
Get-NetNatStaticMapping -NatName NATRed | ft ExternalPort, InternalIPAddress, InternalPort -Auto
Get-NetConnectionProfile | ft InterfaceAlias, NetworkCategory -Auto       # la red del servidor: DomainAuthenticated
```

- Nombre de la regla: `<App> <puerto(s)>`, para encontrarla fácil.
- **Perfil Domain**: la regla solo vale en la red corporativa; si el servidor cayera en otra red, no queda abierto.
- Si `Add-NetNatStaticMapping` da *error 32 / being used by another process*, el puerto ya lo usa el servidor:
  elige otro.

*Revertir:*
```powershell
Get-NetNatStaticMapping -NatName NATRed | ? ExternalPort -eq 8088 | Remove-NetNatStaticMapping -Confirm:$false
Remove-NetFirewallRule -DisplayName 'Viajes 8088'
```

---

## 12. Nombre DNS (servidor, PowerShell admin)

Un **CNAME por app** hacia `canonapps`. Si el servidor cambia de IP, solo se cambia el registro `canonapps`.
```powershell
Add-DnsServerResourceRecordCName -ComputerName 192.168.3.164 -ZoneName 'corp.cmex.canon.com' -Name 'viajes' -HostNameAlias 'canonapps.corp.cmex.canon.com'
Resolve-DnsName viajes.corp.cmex.canon.com        # canonapps → 192.168.3.83
```
Es solo un nombre interno: no abre puertos ni publica nada a internet.
*Revertir:* `Remove-DnsServerResourceRecord -ComputerName 192.168.3.164 -ZoneName 'corp.cmex.canon.com' -Name 'viajes' -RRType CName -Force`.

---

## 13. HTTPS con la CA interna

La CA del dominio **`SIS-1526.corp.cmex.canon.com\cmex-corp-SIS-1526-CA`** firma al momento con la plantilla
**`WebServer`**, y todas las PCs del dominio ya confían en ella: no hay avisos en el navegador. La **llave privada se
genera en la VM y nunca sale de ella**; al servidor solo viaja la solicitud (CSR) y regresa el certificado (ambos
públicos). Un certificado por VM.

**13.1 Llave y solicitud** (VM, uno por uno). Cambia los nombres:
```bash
sudo mkdir -p /etc/canonapps/tls && sudo chmod 700 /etc/canonapps/tls
```
```bash
sudo openssl req -new -newkey rsa:2048 -nodes -keyout /etc/canonapps/tls/tls.key -out ~/viajes.csr -subj "/CN=viajes.corp.cmex.canon.com" -addext "subjectAltName=DNS:viajes.corp.cmex.canon.com"
```
```bash
sudo chown "$USER": ~/viajes.csr && openssl req -in ~/viajes.csr -noout -text | grep -E 'Subject:|DNS:'
```
(`openssl req` no acepta `-ext`; por eso se revisa con `-text | grep`.)

**13.2 Firmar con la CA** (servidor, PowerShell):
```powershell
New-Item -ItemType Directory -Force C:\tls-canonapps | Out-Null
scp viajes-admin@10.10.0.13:viajes.csr C:\tls-canonapps\
certreq -submit -attrib "CertificateTemplate:WebServer" -config "SIS-1526.corp.cmex.canon.com\cmex-corp-SIS-1526-CA" C:\tls-canonapps\viajes.csr C:\tls-canonapps\viajes.cer
certutil -dump C:\tls-canonapps\viajes.cer | Select-String 'DNS Name|NotAfter|Issuer|CN='
scp C:\tls-canonapps\viajes.cer viajes-admin@10.10.0.13:~/
```

| `certreq` responde | Qué hacer |
|---|---|
| `Certificate retrieved(Issued)` | Listo |
| `Taken Under Submission` + RequestId | Pedir a TI que lo apruebe en la CA |
| `Denied by Policy Module` / permisos | Tu cuenta no puede usar la plantilla: TI lo emite con la misma CSR |

**13.3 Instalar** (VM). El contenedor web debe poder leer la llave: se da al **grupo** del usuario con que corre
(en las apps con nuestro nginx sin root es el **101**; confírmalo en el `Dockerfile` de la app):
```bash
sudo mv ~/viajes.cer /etc/canonapps/tls/tls.crt && rm -f ~/viajes.csr
```
```bash
sudo chown -R root:101 /etc/canonapps/tls && sudo chmod 750 /etc/canonapps/tls && sudo chmod 640 /etc/canonapps/tls/tls.key && sudo chmod 644 /etc/canonapps/tls/tls.crt
```
```bash
sudo openssl x509 -in /etc/canonapps/tls/tls.crt -noout -pubkey | sha256sum; sudo openssl pkey -in /etc/canonapps/tls/tls.key -pubout | sha256sum
```
Los **dos hashes deben ser iguales** (certificado y llave son pareja).

**13.4 Activar en la app.** Depende de la app (ver su `DEPLOY.md`). En Central de Analítica: en `.env`
`TLS_DIR=/etc/canonapps/tls`, `COOKIE_SECURE=true` y sus direcciones con `https://`; luego desplegar. Lo que toda
app debe cumplir con HTTPS:
- Cookies marcadas **`Secure`**.
- Las direcciones de la app (las que van en correos y enlaces) con `https://`.
- `http://` redirige a `https://` en el mismo puerto (nginx: `error_page 497 =301 https://$http_host$request_uri;`).
- **HSTS apagado** mientras algo con el mismo nombre siga por HTTP: el navegador lo forzaría a HTTPS y dejaría de
  abrir ([03-estandar-nginx.md](../infraestructura/03-estandar-nginx.md#4-hsts)).
- Si la app habla consigo misma por la red interna de Docker (`http://servicio:puerto`), revisa que las cookies
  `Secure` no rompan esas llamadas (nos pasó con Superset: errores comunes).

**13.5 Renovar.** El certificado dura **2 años**: anota la fecha de `NotAfter` en el inventario y renueva **2 meses
antes** repitiendo 13.1–13.3 (con nombres nuevos de archivo) y reiniciando nginx.

*Revertir:* regresar el `.env` a HTTP (guarda antes una copia: `cp -p .env .env.antes-https`) y desplegar.

---

## 14. Registrar la app en Jenkins (despliegue con un botón)

Jenkins entra por SSH a la VM con una **llave que solo puede ejecutar un script** y solo desde la IP de Jenkins.
Aunque alguien robara la llave, no podría abrir una consola ni correr otra cosa.

```
Jenkins (10.10.0.11) ──ssh (llave deploy_viajes)──▶ VM app: authorized_keys
   restrict,command="/usr/local/bin/desplegar-viajes",from="10.10.0.11"  →  git pull + instalar
```

**14.1 Llave de despliegue** (VM de Jenkins: `ssh jenkins-admin@10.10.0.11`):
```bash
docker exec jenkins mkdir -p -m 700 /var/jenkins_home/.ssh
docker exec jenkins ssh-keygen -t ed25519 -N "" -C "jenkins despliegue viajes" -f /var/jenkins_home/.ssh/deploy_viajes
docker exec jenkins cat /var/jenkins_home/.ssh/deploy_viajes.pub          # copia esta línea
docker exec jenkins sh -c 'ssh-keyscan -t ed25519 10.10.0.13 >> ~/.ssh/known_hosts && ssh-keygen -lf ~/.ssh/known_hosts | grep 10.10.0.13'
```

**14.2 Comprobar la huella** (VM de la app). El `SHA256:…` debe ser **idéntico** al que mostró Jenkins (el texto
del final puede variar: es solo una etiqueta):
```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

**14.3 Script de despliegue y llave restringida** (VM de la app). Primero `sudo -v` (para que no pida contraseña a
media pegada). Cambia `<COMANDO DE INSTALACIÓN>` por el de la app (p. ej. `bash instalar.sh`):
```bash
sudo tee /usr/local/bin/desplegar-viajes > /dev/null <<'EOF'
#!/bin/bash
set -euo pipefail
exec 9> /tmp/desplegar-viajes.lock
flock -n 9 || { echo "Ya hay un despliegue en curso."; exit 1; }
cd /srv/bt
echo "== $(date '+%F %T') git pull"; git pull --ff-only; git log --oneline -1
echo "== instalación"; <COMANDO DE INSTALACIÓN>
EOF
sudo chmod 755 /usr/local/bin/desplegar-viajes
```
```bash
read -r -p "Pega la llave pública de Jenkins y Enter: " PUB && echo "restrict,command=\"/usr/local/bin/desplegar-viajes\",from=\"10.10.0.11\" $PUB" >> ~/.ssh/authorized_keys
```
```bash
tail -1 ~/.ssh/authorized_keys | cut -c1-110      # restrict,command="/usr/local/bin/desplegar-viajes",from="10.10.0.11" ssh-ed25519 …
```

| Pieza | Para qué |
|---|---|
| `flock` | Un despliegue a la vez |
| `git pull --ff-only` | Nunca mezcla: si alguien cambió algo a mano en la VM, se detiene |
| `restrict` | Sin consola, sin reenvíos, sin agente |
| `command="…"` | Solo puede correr ese script, pida lo que pida |
| `from="10.10.0.11"` | Solo vale desde la VM de Jenkins |

**14.4 El job** (Jenkins en el navegador: https://jenkins.corp.cmex.canon.com:8090):
1. **+ Nueva tarea** › nombre `desplegar-viajes` › **Pipeline** › OK.
2. En **Pipeline** › Definición *Pipeline script*, pega:
```groovy
pipeline {
  agent any
  options {
    disableConcurrentBuilds()
    timeout(time: 30, unit: 'MINUTES')
    buildDiscarder(logRotator(numToKeepStr: '30'))
  }
  stages {
    stage('Desplegar viajes') {
      steps {
        sh 'ssh -i "$HOME/.ssh/deploy_viajes" -o BatchMode=yes -o StrictHostKeyChecking=yes viajes-admin@10.10.0.13'
      }
    }
  }
}
```
3. **Guardar** › **Construir ahora** › clic en **#1** › **Salida de consola**: debe terminar en `Finished: SUCCESS`.

El despliegue es **manual a propósito**: una persona decide cuándo sale a producción. Si la instalación necesita
confirmación humana (p. ej. cambios en un DW de producción), el script se detiene y ese despliegue se hace a mano.

*Revertir:* borrar el job, la última línea de `~/.ssh/authorized_keys` de la VM y la llave
(`docker exec jenkins rm /var/jenkins_home/.ssh/deploy_viajes*`).

---

## 15. Respaldos

Dos capas (detalle en `infraestructura/06-respaldos.md`):

| Capa | Qué | Cómo |
|---|---|---|
| **App** (dentro de la VM) | Bases, archivos subidos, `.env` | Script de respaldo de la app + `cron`. Ejemplo (Central de Analítica): `(crontab -l 2>/dev/null; echo '30 2 * * * cd /opt/central-analitica && bash infra/respaldo/respaldar.sh /respaldos/central-analitica 30 >> "$HOME/respaldo-analitica.log" 2>&1') \| crontab -` |
| **Servidor completo** | Discos de todas las VMs (H:) | **Arcserve** de TI, diario 21:00, a `\\SIS-2171`. La VM nueva queda incluida sola por estar en H: |

Carpeta local de respaldos con permisos cerrados: `sudo mkdir -p /respaldos && sudo chown -R <usuario>: /respaldos && chmod 700 /respaldos`.
Prueba el respaldo **a mano** una vez antes de programarlo, y pide a TI una **restauración de prueba**.

---

## 16. Comprobar y anunciar

**Desde otra PC** (no desde el servidor):
- `https://viajes.corp.cmex.canon.com:8088` abre **con candado y sin avisos**, e inicia sesión.
- `http://viajes.corp.cmex.canon.com:8088` te manda solo a `https://`.
- Jenkins › **Construir ahora** termina en `SUCCESS`.

**Dar de alta en la observabilidad** (~20 min): exportadores en la VM, la VM y la dirección de la app en Prometheus.
Paso a paso: [herramientas/observabilidad.md, sección 4](../herramientas/observabilidad.md#4-agregar-una-vm-nueva-de-canonapps).
Al terminar, la VM aparece en el «Mapa de VMs» de Grafana y quedan activas sus alertas por correo.

**Checklist antes de anunciarla:**
- [ ] `ufw` activo; SSH solo desde 10.10.0.0/24; tu llave funciona.
- [ ] Solo nginx publica puerto (`docker ps --format '{{.Names}} {{.Ports}}'`).
- [ ] Regla de firewall del servidor en perfil **Domain**.
- [ ] HTTPS activo, cookies `Secure`, fecha de vencimiento anotada.
- [ ] Respaldo programado, probado a mano, y la VM dentro de Arcserve.
- [ ] Job de Jenkins con llave restringida.
- [ ] VM y app en el «Mapa de VMs» de Grafana (estado «Arriba», sitio con código 200 y días del certificado).
- [ ] Revisión de la VM sin sorpresas (anexo B).
- [ ] **Inventario actualizado**: VM, IP, puertos, regla, DNS, llaves, certificado y bitácora.
- [ ] Contraseñas en el gestor; nada pegado en chats.

---

## 17. Reglas de firewall: el estándar completo

**Servidor físico (Windows):**

| Regla | Puerto | Perfil | Desde | Por qué |
|---|---|---|---|---|
| `<App> <puerto>` (una por app) | El externo de la app | **Domain** | Red corporativa | Usuarios de la app |
| `Jenkins 8090` | 8090 | Domain | Red corporativa | Despliegues |
| `Observabilidad 8089` | 8089 | Domain | Red corporativa | Grafana |
| windows_exporter (la crea su instalador) | 9182 | — | **Solo 10.10.0.12** | Métricas del servidor físico para Prometheus |
| Escritorio remoto (Windows) | 3389 | Domain | *Hoy: cualquiera.* Objetivo: solo IPs de administradores | Administración |
| WinRM (Windows) | 5985, 47001 | Domain/Private | *Hoy: cualquiera.* Objetivo: solo administradores | Administración |
| Hyper-V (VMConnect) | 2179 | — | *Hoy: cualquiera.* Objetivo: solo administradores | Consola de VMs |
| SMB | 445 | — | Firma **obligatoria**; SMB1 apagado | Archivos, Arcserve |
| 80/443 | IIS «TSO OpCenter» | — | — | **No es nuestro**: no tocar |

**Dentro de cada VM (`ufw`):**

| Regla | Valor |
|---|---|
| Entrada por omisión | **deny** |
| Salida por omisión | allow |
| SSH 22/tcp | Solo desde `10.10.0.0/24` (servidor y Jenkins) |
| Puerto de la app | Abierto (el interno, p. ej. 80) |
| node-exporter 9100/tcp | Solo desde `10.10.0.12` (observabilidad). cAdvisor `:8081` no necesita regla: escucha en la IP interna |
| Todo lo demás | Cerrado. Bases, API y servicios internos **no** publican puerto en Docker |

**Comprobar desde tu PC** qué responde en el servidor (no debe aparecer nada nuevo sin estar en el inventario):
```powershell
80,443,8086,8087,8088,8090 | % { [pscustomobject]@{Puerto=$_; Abierto=(Test-NetConnection 192.168.3.83 -Port $_ -WarningAction SilentlyContinue).TcpTestSucceeded} }
```

---

## Anexo A. Revisión del servidor (solo lee)

Servidor, PowerShell admin:
```powershell
"== Firewall perfiles"; Get-NetFirewallProfile | ft Name, Enabled, DefaultInboundAction -Auto
"== Reglas sensibles"; Get-NetFirewallRule -Direction Inbound -Enabled True -Action Allow | % { $f = $_ | Get-NetFirewallPortFilter; $a = $_ | Get-NetFirewallAddressFilter; if ($f.LocalPort -match '^(80|443|445|139|135|2179|3389|5985|47001|80[0-9][0-9])$') { [pscustomobject]@{Regla=$_.DisplayName; Puerto=($f.LocalPort -join ','); Desde=($a.RemoteAddress -join ','); Perfil=$_.Profile} } } | Sort Puerto | ft -Auto -Wrap
"== NAT"; Get-NetNatStaticMapping | ft ExternalPort, InternalIPAddress, InternalPort -Auto
"== SMB"; Get-SmbServerConfiguration | fl EnableSMB1Protocol, RequireSecuritySignature
"== RDP NLA"; (Get-CimInstance -Namespace root\cimv2\TerminalServices -ClassName Win32_TSGeneralSetting).UserAuthenticationRequired
"== Admins"; Get-LocalGroupMember Administrators | ft Name -Auto
"== Defender"; Get-MpComputerStatus | fl RealTimeProtectionEnabled, AntivirusSignatureLastUpdated
"== Parches"; Get-HotFix | sort InstalledOn -Descending | select -First 3 | ft HotFixID, InstalledOn -Auto
"== VMs"; Get-VM | ft Name, State, Uptime, @{n='RAM GB';e={$_.MemoryStartup/1GB}}, ProcessorCount -Auto
"== Disco H"; Get-Volume H | ft @{n='LibreGB';e={[int]($_.SizeRemaining/1GB)}} -Auto
```

## Anexo B. Revisión de una VM (`~/auditar.sh`)

```bash
cat > ~/auditar.sh <<'EOF'
#!/bin/bash
echo "== $(hostname) — $(. /etc/os-release; echo $PRETTY_NAME)"; uptime -p
echo "== Puertos escuchando"; ss -tlnH | awk '{print $4}' | sort -u
echo "== Firewall"; sudo ufw status verbose | head -12
echo "== Contenedores"; docker ps --format 'table {{.Names}}\t{{.Ports}}\t{{.Status}}'
echo "== SSH"; sudo sshd -T | grep -E '^(passwordauthentication|permitrootlogin|pubkeyauthentication|x11forwarding|maxauthtries) '
echo "== Llaves autorizadas"; cut -c1-90 ~/.ssh/authorized_keys 2>/dev/null
echo "== Usuarios con consola"; getent passwd | awk -F: '$7 ~ /(bash|sh)$/ {print $1}'
echo "== Grupos sudo y docker"; getent group sudo docker
echo "== Actualizaciones automáticas"; systemctl is-enabled unattended-upgrades; apt list --upgradable 2>/dev/null | grep -c upgradable
echo "== Permisos .env"; stat -c '%a %U %n' /opt/*/.env /srv/*/.env 2>/dev/null
echo "== Certificado"; sudo openssl x509 -in /etc/canonapps/tls/tls.crt -noout -enddate 2>/dev/null
echo "== Disco"; df -h / | tail -1
EOF
bash ~/auditar.sh
```

## Anexo C. Destrabar una VM sin tocar las demás

Si una VM se queda en *Stopping* y no responde (servidor, PowerShell admin):
```powershell
$vm = 'NOMBRE'      # ← SOLO la VM trabada
$id = (Get-VM $vm).Id.Guid
$p  = Get-CimInstance Win32_Process -Filter "Name='vmwp.exe'" | ? { $_.CommandLine -match $id }
$p | ft ProcessId, CommandLine -Auto -Wrap      # debe salir UNO y con ese Id
Stop-Process -Id $p.ProcessId -Force
Get-VM | ft Name, State -Auto                   # las demás deben seguir Running
```
Si `Get-VM` falla por completo: `Get-Service vmms` → `Start-Service vmms` (no apaga las VMs que corren).

## Anexo D. Retirar una app por completo

En orden inverso (anota todo en la bitácora):
1. Observabilidad: quitar la VM y sus direcciones de Prometheus **antes** de apagarla, o llegará la alerta «no responde»
   ([herramientas/observabilidad.md](../herramientas/observabilidad.md#retirar-una-vm)).
2. Jenkins: borrar el job y la llave `deploy_<app>`.
3. DNS: `Remove-DnsServerResourceRecord … -Name '<app>' -RRType CName -Force`.
4. Servidor: quitar el reenvío NAT y la regla de firewall (sección 11, *Revertir*).
5. GitHub: borrar la deploy key de la VM.
6. Respaldo final de la app y confirmación con TI de que Arcserve tiene la última copia.
7. `Stop-VM <vm>; Remove-VM <vm> -Force` y, solo cuando ya no se necesite, `Remove-Item H:\HyperV\VMs\<vm> -Recurse`.
8. Liberar IP y puerto en la tabla 0.3 y en el inventario.
