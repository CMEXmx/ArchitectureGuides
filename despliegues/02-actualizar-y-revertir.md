# Actualizar, revertir y restaurar

Cómo sacar una versión nueva de una app ya desplegada, cómo regresar si sale mal y cómo recuperar datos.

## 1. Flujo normal: actualizar con Jenkins

```
Cambio revisado → merge a main → Jenkins «Construir ahora» → git pull --ff-only + instalador → comprobar
```

1. **Antes:** que el cambio esté en `main`, probado en desarrollo, y que sepas si trae **migraciones** o cambios de
   `.env` (variables nuevas). Si trae variables nuevas, agrégalas al `.env` de la VM **antes** de desplegar.
2. **Momento:** con poco uso. Avisa si la app se va a reiniciar.
3. **Respaldo previo** si hay migraciones (VM):
   ```bash
   cd /opt/<app> && bash infra/respaldo/respaldar.sh /respaldos/<app> 30
   ```
4. **Desplegar:** Jenkins › job de la app › **Construir ahora** › #N › **Salida de consola**.
5. **Leer el final:** `LISTO` y `Finished: SUCCESS`. Lee también los `AVISO:` del instalador aunque haya terminado bien.
6. **Comprobar desde otra PC:** abrir la app, iniciar sesión, probar lo que cambió.

| Jenkins termina en | Qué significa | Qué hacer |
|---|---|---|
| `SUCCESS` | Desplegado | Comprobar |
| `FAILURE` con `[ALTO] …` | El instalador se detuvo **antes** de cambiar lo que corre (configuración, variables, certificado, migración) | Corregir lo que dice y volver a desplegar: sigue donde se quedó |
| `FAILURE` en `git pull` (`Not possible to fast-forward`) | Alguien cambió archivos a mano en la VM | En la VM: `git status`; guardar lo necesario y `git checkout -- <archivo>`. Nunca editar código en la VM |
| `Ya hay un despliegue en curso` | Otro despliegue corre | Esperar |
| Se queda pidiendo confirmación | Un cambio requiere una persona (p. ej. vistas de un DW de producción) | Hacer ese despliegue a mano en la VM |

## 2. Actualizar a mano (sin Jenkins)

Solo si Jenkins no está disponible o el instalador pide confirmación (VM):
```bash
cd /opt/<app>
git pull --ff-only && git log --oneline -1
bash instalar.sh            # o el comando de instalación de la app
```

## 3. Revertir

### 3.1 Preferido: revertir el commit

Deja historia limpia y la VM sigue en `main`.
```powershell
# tu PC
git revert <commit-malo>          # sin comillas dobles en el mensaje si usas PowerShell 5.1
git push
```
Luego Jenkins › **Construir ahora**.

### 3.2 Urgente: volver la VM a un commit anterior

Si no puedes esperar el revert (VM):
```bash
cd /opt/<app>
git log --oneline -5                  # identifica el último bueno
git checkout <commit-bueno>
bash instalar.sh
```
La VM queda en *detached HEAD*: **Jenkins fallará** en el siguiente `git pull` hasta que, ya con el revert en `main`,
regreses con `git checkout main && git pull --ff-only` y despliegues de nuevo.

### 3.3 Por etiqueta de imagen (si la app versiona imágenes)

Ejemplo Central de Analítica: poner la etiqueta anterior en `HS_VERSION` del `.env` y `ca up -d` (las imágenes viejas
siguen en la VM).

### 3.4 Migraciones

Las migraciones **no se deshacen**. Por eso deben ser **solo aditivas** (agregar columnas, tablas, vistas) para que la
versión anterior siga funcionando. Si una migración rompe compatibilidad, la nota del cambio lo debe decir y el
regreso es **restaurar la base** (sección 4).

### 3.5 Configuración

Antes de cambiar el `.env`, copia: `cp -p .env .env.antes-<cambio>`. Revertir: `cp -p .env.antes-<cambio> .env` y
volver a instalar.

## 4. Restaurar datos

Cada app documenta sus comandos exactos (Central de Analítica: `docs/OPERACION.md`). Patrón general:

1. Detener lo que escribe en la base (`ca stop api`).
2. Copiar el respaldo al contenedor de la base y restaurarlo (`RESTORE DATABASE … WITH REPLACE` / `pg_restore --clean`).
3. Borrar el archivo temporal y arrancar (`ca start api`).
4. Comprobar desde la app.

**VM perdida o que no arranca:**
- *Opción A (rápida):* pedir a TI que restaure la VM completa desde Arcserve (`\\SIS-2171`).
- *Opción B:* VM nueva con la guía [01](01-app-nueva-en-hyper-v.md), mismo `.env`, instalar y restaurar los
  respaldos de la app.

## 5. Después de cualquier cambio

- [ ] La app abre desde otra PC; login y lo que cambió funcionan.
- [ ] `docker compose ps`: todo `Up`/`healthy`.
- [ ] Si cambió red, puertos, certificados o llaves: inventario y bitácora actualizados.
