# Respaldos

Sin respaldo programado **y una restauración probada**, una app no se anuncia.

## 1. Dos capas

| Capa | Qué protege | Contra qué | Quién |
|---|---|---|---|
| **App** (dentro de la VM) | Bases de la app, archivos subidos, `.env`, metadatos de herramientas | Datos borrados por error, actualización fallida, base dañada. Restauración en minutos | La app (script + `cron`) |
| **Servidor completo** (Arcserve) | Discos C: y H: — todas las VMs, con los respaldos de la capa 1 adentro | VM que no arranca, disco dañado, pérdida del servidor, ransomware | TI |

Lo que vive en SQL Server corporativos (DW, seguridad, RH) lo respalda el **DBA**, no la app.

## 2. Arcserve (servidor completo)

| Dato | Valor |
|---|---|
| Agente | Arcserve UDP Agent en SIS-3007 (servicio `CASAD2DWebSvc`; consola https://localhost:8014) |
| Qué | Volúmenes **C:** y **H:**, con VSS (copia consistente con las VMs encendidas) |
| Cuándo | Diario 21:00, incremental (~4 min) |
| Destino | `\\SIS-2171\UDP_AUDP0002` (otro servidor) |
| Una VM nueva | Queda incluida sola por estar en H: |

Comprobar la última ejecución (servidor, PowerShell):
```powershell
$log = Get-ChildItem 'C:\Program Files\Arcserve\Unified Data Protection\Engine\Logs\Backup-*' | Sort LastWriteTime -Desc | Select -First 1
$log.Name; Select-String -Path $log.FullName -Pattern 'Backup method of volume|Succeeded to backup volume' | % { $_.Line.Trim() }
```

## 3. Respaldo de la app

Cada app trae su script (ejemplo: `HistoricalSalesNZ/infra/respaldo/respaldar.sh`). Lo que debe hacer:

1. Respaldar la base **dentro de su contenedor** con verificación (`BACKUP … WITH CHECKSUM` + `RESTORE VERIFYONLY`) y
   sacarla comprimida.
2. Respaldar otras bases o metadatos (p. ej. `pg_dump -Fc` de Superset) y comprobar que se pueden leer.
3. Guardar los archivos de configuración con secretos con permisos 600.
4. Borrar los de más de N días.
5. Terminar con una línea clara (`listo en … (se conservan N días)`) para el log.

Programarlo (VM, como el usuario de administración):
```bash
sudo mkdir -p /respaldos/<app> && sudo chown -R "$USER": /respaldos && chmod 700 /respaldos
cd /opt/<app> && bash infra/respaldo/respaldar.sh /respaldos/<app> 30        # primero a mano
(crontab -l 2>/dev/null; echo '30 2 * * * cd /opt/<app> && bash infra/respaldo/respaldar.sh /respaldos/<app> 30 >> "$HOME/respaldo-<app>.log" 2>&1') | crontab -
crontab -l
```
El `cron` usa la hora de la VM (`timedatectl`); si está en UTC, 02:30 son las 20:30 en México (también fuera de horario).

Herramientas con volumen propio (Jenkins): respaldo semanal en `/etc/cron.d/` como root — ver
[herramientas/jenkins.md](../herramientas/jenkins.md#5-respaldo). En `cron.d`, el `%` se escribe `\%` y la
redirección al log debe cubrir **todo** el comando (`{ …; } >> log 2>&1`).

## 4. Estado actual

| Qué | Dónde | Cuándo | Conserva |
|---|---|---|---|
| Central de Analítica (base, Superset, `.env`) | VM: `/respaldos/central-analitica` · log `~/respaldo-analitica.log` | Diario 02:30 | 30 días |
| Jenkins (volumen completo) | VM: `/opt/jenkins/respaldos` · log `/var/log/respaldo-jenkins.log` | Domingo 03:00 | 8 semanas |
| Servidor completo | `\\SIS-2171` (Arcserve) | Diario 21:00 | Según TI |

## 5. Probar una restauración

- **App:** en una VM de prueba (nunca en producción), restaurar el `.bak` y el `.dump` y abrir la app contra ellos.
  Instrucciones de cada app en su `docs/OPERACION.md` o `DEPLOY.md`.
- **Servidor:** pedir a TI (responsable de SIS-2171) restaurar una VM a otra carpeta y arrancarla sin red.
- Anotar la fecha de la última prueba en el inventario. Se repite al menos **una vez al año** y tras cambios grandes.

## 6. Revisión rápida

| Pregunta | Comando |
|---|---|
| ¿Corrió el de la app? | VM: `tail -3 ~/respaldo-<app>.log` y `ls -lh /respaldos/<app>` |
| ¿Corrió el de Jenkins? | VM jenkins: `sudo ls -lh /opt/jenkins/respaldos` |
| ¿Corrió Arcserve? | Servidor: sección 2 |
