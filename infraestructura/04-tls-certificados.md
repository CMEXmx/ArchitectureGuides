# Certificados TLS (HTTPS)

## 1. La CA interna

| Dato | Valor |
|---|---|
| CA | `SIS-1526.corp.cmex.canon.com\cmex-corp-SIS-1526-CA` (Enterprise Root CA del dominio) |
| Raíz válida hasta | 2031-09-24 |
| Confianza | Las PCs del dominio **ya confían** en ella (instalada por TI): no hay avisos en el navegador |
| Plantilla | **`WebServer`** — la cuenta de administración la puede pedir y se emite al momento |
| Vigencia de lo emitido | 2 años |

Comprobar la CA desde el servidor: `certutil -TCAInfo`. Comprobar que una PC confía en ella:
```powershell
Get-ChildItem Cert:\LocalMachine\Root | ? Subject -match 'SIS-1526' | ft Subject, NotAfter -Auto
```

## 2. Reglas

1. **La llave privada se genera en la VM y nunca sale de ella.** Al servidor solo viaja la solicitud (`.csr`) y
   regresa el certificado (`.cer`); ambos son públicos.
2. **Un certificado por VM**, con todos los nombres por los que se entra a ella (SAN).
3. RSA 2048 (lo que acepta la plantilla).
4. Carpeta en la VM: `/etc/canonapps/tls/` con `tls.crt` (644) y `tls.key` (640), dueño `root` y **grupo del usuario
   del contenedor** que los lee (nginx = 101); carpeta 750.
5. La fecha de vencimiento se anota en la tabla de abajo y se renueva **2 meses antes**.
6. Nada de certificados autofirmados ni de CAs propias: enseñan a la gente a ignorar el aviso del navegador.

## 3. Emitir

Pasos con comandos completos: [despliegues/01, sección 13](../despliegues/01-app-nueva-en-hyper-v.md#13-https-con-la-ca-interna).
Resumen:

| # | Dónde | Qué |
|---|---|---|
| 1 | VM | `openssl req -new -newkey rsa:2048 -nodes -keyout /etc/canonapps/tls/tls.key -out ~/<app>.csr -subj "/CN=<nombre>" -addext "subjectAltName=DNS:<nombre>[,DNS:<otro>]"` |
| 2 | Servidor | `scp` de la CSR a `C:\tls-canonapps\` |
| 3 | Servidor | `certreq -submit -attrib "CertificateTemplate:WebServer" -config "SIS-1526.corp.cmex.canon.com\cmex-corp-SIS-1526-CA" <csr> <cer>` |
| 4 | Servidor | `certutil -dump <cer>` (nombres y `NotAfter`) y `scp` del `.cer` a la VM |
| 5 | VM | Mover a `tls.crt`, permisos, y comprobar que certificado y llave son pareja (hashes de la llave pública iguales) |
| 6 | VM | Activar en la app y desplegar |

## 4. Renovar

1. Repite los pasos 1–5 con archivos nuevos (`nuevo.key`, `nuevo.csr`), sin tocar los vigentes.
2. Comprueba la pareja y reemplaza `tls.crt`/`tls.key` con los mismos dueños y permisos.
3. Recrea el nginx para que lea los archivos nuevos: en la app, despliega desde Jenkins; en Jenkins,
   `cd /opt/jenkins && docker compose up -d --force-recreate nginx`. Un `restart` puede seguir viendo los archivos viejos.
4. Desde tu PC: el candado debe mostrar la fecha nueva. Actualiza la tabla.

## 5. Certificados emitidos

| Nombre(s) | VM | Emitido | Vence | Renovar en |
|---|---|---|---|---|
| analitica.corp.cmex.canon.com, canonapps.corp.cmex.canon.com, estudio.corp.cmex.canon.com | central-analitica | 2026-12-30 (reemitido para sumar `estudio`) | **2028-12-29** | Octubre 2028 |
| jenkins.corp.cmex.canon.com | jenkins | 2026-12-30 | **Diciembre 2028** | Octubre 2028 |
| grafana.corp.cmex.canon.com | observabilidad | 2026-12-30 | **2028-12-29** | Octubre 2028 |

La observabilidad vigila los días que le quedan a cada certificado y **avisa por correo 30 días antes** (y otra vez a
los 7). Ver [herramientas/observabilidad.md](../herramientas/observabilidad.md#7-alertas-por-correo).

## 6. Lo que la app debe cumplir con HTTPS

- Cookies `Secure`.
- Direcciones propias (las de correos y enlaces) con `https://`.
- `http://` redirige a `https://` (nginx, `error_page 497`).
- Llamadas internas por HTTP entre contenedores que usen cookies: enviarlas explícitas (un cliente HTTP no manda
  cookies `Secure` por `http://`; nos pasó con Superset).
- HSTS solo cuando todo el nombre vaya por HTTPS ([03-estandar-nginx.md](03-estandar-nginx.md)).
