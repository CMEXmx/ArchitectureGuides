# Estándar nginx

nginx es **la única puerta** de cada app: recibe al navegador, pone las cabeceras de seguridad, limita intentos de
login, oculta lo interno y, con HTTPS, cifra. Ejemplo vivo: `HistoricalSalesNZ/infra/nginx/`.

## 1. Imagen

```dockerfile
FROM nginx:1.30.8@sha256:7559…              # versión + digest
COPY nginx.conf /etc/nginx/nginx.conf
COPY modo-http/ /etc/nginx/modo/           # por omisión HTTP; con HTTPS se monta modo-https/ encima
USER 101:101                               # sin root (puede abrir el 80 dentro del contenedor)
```
```nginx
pid /tmp/nginx.pid;                        # con disco de solo lectura, el pid va a /tmp
```
En el compose: `read_only: true` y `tmpfs: [/tmp, "/var/cache/nginx:uid=101,gid=101"]`.

## 2. Lo que todo `nginx.conf` debe tener

```nginx
http {
    server_tokens off;                                   # no anunciar la versión
    client_max_body_size 30M;                            # al tamaño real de los archivos que acepta la app
    resolver 127.0.0.11 valid=5s ipv6=off;               # DNS de Docker; evita 502 largos tras reiniciar un servicio

    # Límite de intentos de login por IP (frena que alguien pruebe contraseñas y bloquee cuentas del AD)
    limit_req_zone $binary_remote_addr zone=login:10m rate=5r/m;
    limit_req_status 429;

    server {
        include /etc/nginx/modo/app.conf;                # listen (+ certificado con HTTPS)

        # Cabeceras de seguridad en TODAS las respuestas («always» = también en errores)
        add_header X-Frame-Options "DENY" always;
        add_header X-Content-Type-Options "nosniff" always;
        add_header Referrer-Policy "strict-origin-when-cross-origin" always;
        add_header Permissions-Policy "camera=(), microphone=(), geolocation=(), payment=(), usb=()" always;
        add_header Cross-Origin-Opener-Policy "same-origin-allow-popups" always;
        add_header Cross-Origin-Resource-Policy "same-origin" always;

        location ^~ /api/v1/ { return 404; }             # la API interna no se publica

        location = /api/auth/login {
            limit_req zone=login burst=5 nodelay;
            …proxy igual que «/»…
        }

        location / {
            set $web_upstream http://web:3000;           # variable = se resuelve en cada petición
            proxy_pass $web_upstream;
            proxy_set_header Host $http_host;            # con puerto: la protección de origen del BFF lo compara
            proxy_set_header X-Forwarded-Host $http_host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

| Regla | Por qué |
|---|---|
| La Content-Security-Policy la pone la app (p. ej. `next.config.ts`) | La app sabe qué recursos usa |
| Si una `location` tiene su propio `add_header`, **deja de heredar** los del `server` | Repetir ahí las cabeceras de seguridad |
| La API interna (FastAPI, etc.) **no** se publica | El navegador solo habla con el web (BFF); nadie se salta su protección ni ve `/docs` |
| Rutas internas de otros servicios (p. ej. login por API de Superset) → `return 404` | Cerrar lo que el navegador no necesita |
| `X-Frame-Options DENY` excepto donde se incrusta a propósito | En Superset se omite: su CSP `frame-ancestors` solo permite a la app |

## 3. HTTP y HTTPS en el mismo código

El `nginx.conf` no lleva `listen`: lo trae un archivo de **modo**, elegido por el compose de producción según
`TLS_DIR` del `.env`.

```
infra/nginx/
├── nginx.conf
├── modo-http/   app.conf → listen 80;              superset.conf → listen 8091;
└── modo-https/  app.conf → listen 80 ssl; include tls-comun.conf;
                 tls-comun.conf (certificado, protocolos, redirección)
```
```yaml
# docker-compose.prod.yml
    volumes:
      - ./infra/nginx/modo-http${TLS_DIR:+s}:/etc/nginx/modo:ro          # con TLS_DIR → modo-https
      - ${TLS_DIR:-./infra/nginx/modo-http}:/etc/nginx/tls:ro
```
`tls-comun.conf`:
```nginx
ssl_certificate     /etc/nginx/tls/tls.crt;
ssl_certificate_key /etc/nginx/tls/tls.key;
ssl_protocols TLSv1.2 TLSv1.3;
ssl_prefer_server_ciphers off;
ssl_session_cache shared:TLS:10m;
ssl_session_timeout 1d;
ssl_session_tickets off;
error_page 497 =301 https://$http_host$request_uri;   # http:// al puerto HTTPS → redirige a https://
```

- **Mismo puerto** para HTTP y HTTPS: los usuarios solo cambian `http` por `https`, y los enlaces viejos redirigen.
- El instalador prueba `nginx -t` **con el certificado montado** antes de reemplazar el nginx que corre.

## 4. HSTS

HSTS obliga al navegador a usar HTTPS en un **nombre**, en **todos sus puertos**. Se activa solo cuando **todo** lo
que cuelga de ese nombre va por HTTPS — si no, deja de abrir lo que siga por HTTP. Desde 2026-12-30 los tres
puertos publicados (8086, 8087 y 8090) van por HTTPS, así que ya se puede activar. Al activarlo, empezar corto y subir:
```nginx
add_header Strict-Transport-Security "max-age=300" always;      # luego 31536000
```
Sin `includeSubDomains` salvo que se revise toda la zona.

## 5. Comprobar

Desde tu PC:
```powershell
curl.exe -sI https://<app>.corp.cmex.canon.com:<puerto>/ | Select-String 'X-Frame|X-Content|Referrer|Server'
curl.exe -s -o NUL -w "%{http_code} -> %{redirect_url}`n" http://<app>.corp.cmex.canon.com:<puerto>/
```
`Server: nginx` sin versión; la segunda línea debe dar `301 -> https://…`.
