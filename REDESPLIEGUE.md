# Redespliegue en frío — Apex Vision

Cómo volver a levantar Apex Vision desde cero después de la hibernación del
2026-08-05. Contrastado contra el despliegue real que estuvo vivo, no contra lo que
la documentación *suponía*. Contexto e inventario: [HIBERNACION.md](HIBERNACION.md).

**Lo único que no está en este repositorio son los valores de `.env.prod`.** Todo lo
demás (código, migraciones, frontend, proxy, CI) se reconstruye desde aquí.

---

## Paso 0 — Elige la topología

Esta decisión determina la mitad de los pasos siguientes. No la saltes.

| | **A. VPS dedicado** | **B. VPS compartido** |
|---|---|---|
| Otro proyecto usa el 80/443 | no | sí |
| Proxy | Caddy en contenedor | Caddy del host (systemd) |
| Config del proxy | `deploy/Caddyfile` | `deploy/Caddyfile.host` |
| Comando de arranque | con overlay `-f docker-compose.prod.yml` | **sin** overlay |
| Era la de producción hasta 2026-08-05 | no | **sí** |

⚠️ Elegir A en un VPS compartido provoca un choque de puertos que tumba **los dos**
proyectos. Ver HIBERNACION.md §4.

---

## Paso 1 — Requisitos del servidor

```bash
# Docker + plugin de compose
curl -fsSL https://get.docker.com | sh
docker compose version   # debe responder v2.x

# Solo topología B: Caddy en el host
sudo apt install -y caddy
```

Dimensionado: el stack pedía ~450 MB de RAM en reposo y ~5,4 GB de disco en imágenes,
más ~21 GB de caché de build durante el `--build`. **En un servidor de 4 GB, construye
con el otro proyecto parado o te quedarás sin memoria.** Recomendado: 4 GB de RAM y
40 GB de disco libres para el build.

DNS — dos registros A al IP del servidor, **antes** de arrancar el proxy (si no, la
emisión del certificado falla):

- `apexvision.<tu-dominio>`
- `storage.apexvision.<tu-dominio>`

---

## Paso 2 — Código

```bash
git clone https://github.com/69kingDavid69/apex-vision.git jupiter
cd jupiter
git checkout developer     # la rama que estaba en producción
git log -1                 # debe verse 94bb6fc o posterior
```

`main` y `developer` apuntan al mismo commit desplegado. El CI se dispara con pushes a
`developer`.

---

## Paso 3 — Configuración (`.env.prod`)

```bash
cp .env.prod.example .env.prod
```

Rellena las 33 claves. Si conservas el respaldo, la ruta rápida es copiar el
`env.prod.SECRETO` de `~/Desktop/apex-vision-hibernacion/datos/` y renombrarlo — trae
los valores exactos que funcionaban.

Si empiezas de cero, lo que hay que generar o pedir:

```bash
openssl rand -hex 32   # JWT_SECRET
openssl rand -hex 24   # DB_PASSWORD
openssl rand -hex 24   # MINIO_SECRET_KEY  (y un MINIO_ACCESS_KEY legible)
openssl rand -hex 16   # RABBITMQ_PASS
```

| Grupo | Claves | Nota |
|---|---|---|
| Dominio | `APEX_DOMAIN`, `CORS_ALLOW_ORIGIN`, `MINIO_PUBLIC_ENDPOINT`, `MINIO_PUBLIC_USE_SSL` | `MINIO_PUBLIC_ENDPOINT` = `storage.<APEX_DOMAIN>`, **sin** esquema |
| Base | `DB_USER`, `DB_PASSWORD`, `DB_NAME` | en producción eran `apex` / `jupiter` |
| Auth | `JWT_SECRET`, `JWT_EXPIRY_MINUTES`, `JWT_REFRESH_EXPIRY_HOURS` | |
| Cola | `RABBITMQ_USER`, `RABBITMQ_PASS` | |
| Objetos | `MINIO_ACCESS_KEY`, `MINIO_SECRET_KEY`, `MINIO_BUCKET` | bucket era `jupiter-videos` |
| IA | `OPENAI_API_KEY`, `GROQ_API_KEY`, `DEEPSEEK_API_KEY`, `ELEVENLABS_API_KEY`, `ELEVENLABS_VOICE_ID`, `ELEVENLABS_MODEL_ID` | de pago por uso; ElevenLabs es suscripción |
| Pagos | `STRIPE_SECRET_KEY`, `STRIPE_PUBLISHABLE_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_PRICE_*` (7) | **opcional**: sin `STRIPE_SECRET_KEY` la app corre sin facturación |
| URLs de pago | `BILLING_SUCCESS_URL`, `BILLING_CANCEL_URL` | |

Producción tenía 26 de las 33 claves: le faltaban los 7 `STRIPE_PRICE_*`, o sea que la
facturación estaba conectada pero sin catálogo de precios.

---

## Paso 4 — Arrancar

**Topología B (compartido) — lo que estaba en producción:**

```bash
docker compose --env-file .env.prod up -d --build
```

**Topología A (dedicado):**

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml \
               --env-file .env.prod up -d --build
```

El servicio `migrate` aplica Alembic solo al arrancar y termina; es normal verlo
`Exited (0)`. Las 5 migraciones dejan la base en `0005`, que es el esquema que estaba
en producción.

Primer inquilino y usuarios (solo en una instalación nueva, **no** si vas a restaurar
el dump del Paso 6, que ya los trae):

```bash
docker compose --env-file .env.prod run --rm gateway ./seed
```

---

## Paso 5 — Proxy y TLS

**Topología B:**

```bash
sudo cp deploy/Caddyfile.host /etc/caddy/Caddyfile   # FUSIONA si hay otros proyectos
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl reload caddy
```

⚠️ Si el servidor aloja Apex Trade, su bloque debe seguir presente en ese archivo
(está comentado al final de `Caddyfile.host` para no perderlo). Un `cp` a ciegas
tumba el otro proyecto.

**Topología A:** el contenedor de Caddy monta `deploy/Caddyfile` solo; nada que hacer.

Cortafuegos — el compose base publica puertos internos (5432, 9000/9001, 15672, 8001,
8002, 8080, 5173) en `0.0.0.0`. Hay que bloquearlos desde fuera:

```bash
sudo ufw default deny incoming
sudo ufw allow OpenSSH
sudo ufw allow 80,443/tcp
sudo ufw enable
```

---

## Paso 6 — Restaurar los datos (opcional)

Solo si quieres recuperar las 24 evaluaciones y las grabaciones de demo. Para un
arranque limpio, sáltatelo y usa el `seed` del Paso 4.

```bash
./scripts/restore-data.sh ~/ruta/al/respaldo
```

El script comprueba los checksums, restaura Postgres y devuelve el bucket de MinIO a su
volumen. Ver `scripts/restore-data.sh --help`.

---

## Paso 7 — Verificar (no te fíes de que los contenedores estén "up")

```bash
# 1. Los 9 contenedores sanos (el 10º, migrate, sale con 0)
docker compose --env-file .env.prod ps

# 2. Salud del gateway a través del proxy — TLS incluido
curl -fsS https://apexvision.<dominio>/health

# 3. Esquema al día
docker exec jupiter-postgres psql -U "$DB_USER" -d "$DB_NAME" \
  -tAc "select version_num from alembic_version;"     # → 0005

# 4. El bucket existe
docker exec jupiter-minio mc ls local/ 2>/dev/null || \
  docker exec jupiter-minio ls /data                  # → jupiter-videos

# 5. Los workers consumen de la cola: ninguna cola debe crecer sin límite
docker exec jupiter-rabbitmq rabbitmqctl list_queues name messages consumers
```

Y la prueba que de verdad importa, porque es la que falla en silencio: **abre
`https://apexvision.<dominio>/seller` en un navegador, empieza una sesión en vivo y
comprueba que el agente te oye y te responde con voz.** La cámara y el micro exigen
HTTPS: sobre `http://<ip>` fallan sin decir nada, y el WebSocket `/api/live/ws`
necesita WSS. Un `curl /health` verde no prueba nada de esto.

---

## Paso 8 — Reactivar el CI (opcional)

`.github/workflows/deploy.yml` despliega por SSH en cada push a `developer`. Secretos
del repositorio (Settings → Secrets and variables → Actions):

| Secreto | Valor |
|---|---|
| `SSH_HOST` | IP o host del VPS |
| `SSH_USER` | usuario con acceso a docker y al repo |
| `SSH_PRIVATE_KEY` | clave privada completa, con cabecera y pie |
| `DEPLOY_PATH` | ruta absoluta del repo en el VPS |
| `SSH_PORT` | opcional, por defecto 22 |

⚠️ **En topología B, corrige el workflow antes de activarlo.** Tal como está lanza el
overlay prod, que levanta un Caddy en contenedor y choca con el del host. Quita el
`-f docker-compose.prod.yml` de la línea de `up`.

---

## Resumen del camino corto

```bash
git clone https://github.com/69kingDavid69/apex-vision.git jupiter && cd jupiter
git checkout developer
cp /ruta/respaldo/env.prod.SECRETO .env.prod
docker compose --env-file .env.prod up -d --build
sudo cp deploy/Caddyfile.host /etc/caddy/Caddyfile && sudo systemctl reload caddy
./scripts/restore-data.sh /ruta/respaldo
curl -fsS https://apexvision.<dominio>/health
```
