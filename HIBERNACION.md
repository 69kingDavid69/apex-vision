# Hibernación — Apex Vision fuera del VPS (2026-08-05)

Apex Vision (codename `jupiter`) se **retiró del VPS de Hetzner** el 2026-08-05 para
liberar recursos, que pasan a Apex Trade. **No se abandona el proyecto**: este
documento y [REDESPLIEGUE.md](REDESPLIEGUE.md) existen para que volver a levantarlo
sea un procedimiento, no una arqueología.

> Regla de oro de este documento: **todo lo que estaba vivo solo en el servidor está
> ahora versionado aquí o inventariado abajo con su ubicación exacta.** Si añades algo
> al despliegue en el futuro, añádelo también aquí.

---

## 1. Qué estaba corriendo exactamente

VPS Hetzner CPX22 (2 vCPU AMD, 4 GB RAM, Falkenstein, Ubuntu 24.04), IP
`167.233.110.133`, compartido con Apex Trade.

- **Ruta en el servidor:** `/root/jupiter`
- **Rama desplegada:** `developer` — commit **`94bb6fc`**
  (`merge: incorporate whisper Groq-fallback model fix into developer`)
- **Comando real que mantenía el stack vivo** (verificado en las etiquetas
  `com.docker.compose.*` de los contenedores, no en la documentación):

  ```bash
  docker compose --env-file .env.prod up -d --build
  ```

  Es decir: **solo `docker-compose.yml`**, sin el overlay `docker-compose.prod.yml`.
  Ver §4 para por qué esto importa.

### Contenedores (9) y puertos publicados

| Contenedor | Imagen | Puerto host → contenedor |
|---|---|---|
| `jupiter-gateway` | build `api-gateway/` | `8080 → 8080` |
| `jupiter-frontend` | `nginx:alpine` | `5173 → 80` ⚠️ ver nota |
| `jupiter-worker-scoring` | build | `8002 → 8002` |
| `jupiter-worker-prosody` | build | `8001 → 8001` |
| `jupiter-worker-whisper` | build | (sin puerto, consume de RabbitMQ) |
| `jupiter-worker-pose` | build | (sin puerto, consume de RabbitMQ) |
| `jupiter-postgres` | `postgres:16-alpine` | `5432 → 5432` |
| `jupiter-rabbitmq` | `rabbitmq:3.13-management-alpine` | `5672 → 5672`, `15672 → 15672` |
| `jupiter-minio` | `minio/minio:latest` | `9000-9001 → 9000-9001` |

⚠️ **Nota sobre el 5173:** el frontend se sirve con **nginx**, pero publica en el
`5173` del host — que es el puerto por convención del dev-server de Vite. No es modo
desarrollo. Al redesplegar, el proxy inverso debe apuntar al `5173` del host (o al `80`
del contenedor si el proxy está en la red de Docker).

⚠️ **El frontend NO está horneado en la imagen.** `jupiter-frontend` monta dos *bind
mounts* del disco del host (verificado con `docker inspect`):

```
/root/jupiter/frontend            -> /usr/share/nginx/html
/root/jupiter/frontend/nginx.conf -> /etc/nginx/conf.d/default.conf
```

Sirve los archivos **directamente desde el checkout de git**. Dos consecuencias:

1. **Bueno para la evacuación:** `git clone` restaura el frontend íntegro; no hay nada
   que rescatar del disco. El checkout estaba limpio (`git status` sin cambios), así
   que lo servido == lo versionado.
2. **El comentario del CI está equivocado.** `.github/workflows/deploy.yml` afirma
   *"frontend baked into its nginx image, so a rebuild is required"*. Es falso: con
   bind mount basta el `git reset --hard`, el `--build` no aporta nada al frontend.

Existe también un servicio `migrate` en el compose (one-shot, aplica Alembic).

### Recursos que liberó la evacuación

| Recurso | Cantidad |
|---|---|
| RAM de contenedores | ~450 MB |
| Imágenes Docker | ~5,4 GB (prosody 1,63 GB · pose 1,27 GB · scoring 1,01 GB · whisper 941 MB · gateway 327 MB · migrate 244 MB) |
| Caché de build | ~14,5 GB reclamables |
| Volúmenes | ~972 MB (minio 863 MB · postgres 48 MB · rabbitmq 616 KB · caddy_* 24 KB huérfanos) |

---

## 2. Dominios y DNS (quedan apuntando al VPS)

Los registros A siguen resolviendo al `167.233.110.133`. Tras la evacuación **dejan de
responder** (Caddy ya no tiene bloque para ellos → cierra la conexión):

- `apexvision.zerogate.company` → la app
- `storage.apexvision.zerogate.company` → MinIO (URLs prefirmadas de vídeo)

Decisión pendiente del operador: dejarlos colgando, apuntarlos a una página de
"volvemos pronto", o borrar los registros. **No hace falta tocarlos para redesplegar**
si se vuelve al mismo VPS.

Los certificados TLS de Let's Encrypt de ambos dominios estaban emitidos por el Caddy
del host (`/var/lib/caddy/.local/share/caddy/certificates/`). Caducan y **no se
renuevan**; al redesplegar, Caddy los reemite solo. No hay nada que respaldar ahí.

---

## 3. Servicios de terceros con coste (revisar al hibernar)

El stack no genera consumo si no hay tráfico, pero estas claves siguen activas:

| Servicio | Variable | Modelo de coste | Acción sugerida |
|---|---|---|---|
| OpenAI | `OPENAI_API_KEY` | por uso | sin tráfico, $0. Rotar la clave si el VPS se reasigna |
| Groq | `GROQ_API_KEY` | por uso | sin tráfico, $0 |
| DeepSeek | `DEEPSEEK_API_KEY` | por uso | sin tráfico, $0 |
| ElevenLabs | `ELEVENLABS_API_KEY` | **suscripción mensual** | ⚠️ cancelar o bajar de plan si no se usa |
| Stripe | `STRIPE_*` | por transacción | sin suscripciones activas (ver §5). Desactivar el endpoint de webhook para no acumular reintentos fallidos |

⚠️ **Rotación de claves:** todas estaban en `.env.prod` en el disco del VPS. Si ese
VPS se destruye o se reasigna, rota las claves. Si sigue siendo tuyo y solo se apagó
el stack, no es urgente.

---

## 4. La trampa del doble Caddy (leer antes de redesplegar)

El repositorio contiene `docker-compose.prod.yml`, que levanta **Caddy en un
contenedor** ocupando los puertos 80/443, y `deploy/Caddyfile`, escrito con nombres DNS
de Docker (`gateway:8080`, `frontend:80`, `minio:9000`).

**Eso NO es lo que estaba corriendo.** En este VPS conviven Apex Vision y Apex Trade, y
dos Caddy no pueden compartir el 443. Por eso el proxy real era **Caddy del host, como
servicio de systemd**, con la configuración en `/etc/caddy/Caddyfile` — un archivo que
hasta hoy **no estaba versionado en ningún repositorio**.

Ese archivo está ahora en [`deploy/Caddyfile.host`](deploy/Caddyfile.host).

Las dos topologías son válidas; elige según el destino:

| Destino | Proxy | Archivo a usar |
|---|---|---|
| **VPS dedicado** solo para Apex Vision | Caddy en contenedor | `docker-compose.prod.yml` + `deploy/Caddyfile` |
| **VPS compartido** con otro proyecto | Caddy en el host (systemd) | `deploy/Caddyfile.host` · **sin** el overlay prod |

⚠️ El workflow de CI (`.github/workflows/deploy.yml`) lanza el overlay prod:
`-f docker-compose.yml -f docker-compose.prod.yml`. En un VPS compartido eso **rompe el
proxy del host** por conflicto de puertos. Está anotado en el propio workflow.

---

## 5. Datos respaldados (2026-08-05)

Respaldo completo tomado **antes** del apagado, verificado por SHA-256.

**Ubicación:** `~/Desktop/apex-vision-hibernacion/datos/` (en el Mac del operador).
Fuera del repositorio a propósito: contiene datos de usuario y secretos.

| Archivo | Tamaño | Contenido |
|---|---|---|
| `jupiter-postgres.sql.gz` | 78 KB | `pg_dump` completo (`--no-owner --no-acl`) |
| `jupiter-minio-videos.tar.gz` | 862 MB | bucket `jupiter-videos` (grabaciones de pitches) |
| `jupiter-rabbitmq.tar.gz` | 46 KB | estado de RabbitMQ (colas efímeras; valor bajo) |
| `Caddyfile.host.snapshot` | 619 B | el `/etc/caddy/Caddyfile` tal como estaba |
| `compose-efectivo.resuelto.yml` | 11 KB | ⚠️ **contiene secretos resueltos**. Nunca commitear |
| `env.prod.SECRETO` | 1,2 KB | ⚠️ el `.env.prod` real. Nunca commitear. Es lo único no reconstruible |
| `SHA256SUMS.txt` | 565 B | checksums; los 5 verificados OK |

Copia del respaldo también en el VPS en `/root/jupiter-backup/` (borrable cuando el
respaldo local esté a salvo, p. ej. en un disco externo o almacenamiento cifrado).

### Qué contiene la base de datos (volumen real, pequeño)

| Tabla | Filas |
|---|---|
| `features` | 57 |
| `live_sessions` | 26 |
| `evaluations` | 24 |
| `scores` | 15 |
| `questions` | 6 |
| `session_contexts` | 4 |
| `users` | **2** |
| `at_ledger` / `at_wallets` / `tenants` | 1 cada una |
| `subscriptions` · `payment_events` · `billing_customers` · `coach_messages` · `registration_codes` | **0** |

**Consecuencia de negocio:** cero suscripciones, cero eventos de pago, cero clientes
facturados. Solo 2 usuarios (cuentas de prueba del propio equipo). **Apagar no
interrumpe servicio a ningún cliente que pague** ni incumple ningún compromiso.
Los datos son demos internas — pero se respaldan igual porque las 24 evaluaciones y
las grabaciones son el material de demo del producto.

---

## 6. Estado del repositorio tras la hibernación

- `69kingDavid69/apex-vision` — repo personal, **sincronizado** con el commit
  desplegado. `main` y `developer` ambos en `94bb6fc` (se recuperaron 105 commits que
  solo estaban en el repo de equipo).
- `Jupiter-riwi/jupiter` — repo de equipo, origen de la verdad histórica.

Antes de esta sincronización, `apex-vision` estaba **105 commits por detrás** de lo
desplegado. Redesplegar desde ahí habría perdido, entre otras cosas: el CI de deploy,
el fix de audio del agente en iOS, la PWA móvil, el motor de session-context, el CRUD
de admin y los códigos de registro.

---

## 7. Verificación de que nada se perdió

Lista comprobada el 2026-08-05:

- [x] Código de la rama desplegada presente en `apex-vision` (`94bb6fc`)
- [x] `.github/workflows/deploy.yml` versionado
- [x] `deploy/Caddyfile.host` versionado (antes solo en `/etc/caddy/`)
- [x] Las 26 variables de `.env.prod` cubiertas por `.env.prod.example` (33 claves;
      el ejemplo es un superconjunto — a producción le faltaban los 7 `STRIPE_PRICE_*`)
- [x] Migraciones Alembic versionadas → la base se reconstruye desde el repo.
      Verificado: 5 migraciones en `infra/migrations/versions/`, y la base viva estaba
      en `alembic_version = 0005`, que es la última (`20260704_0005_eval_context.py`).
      Sin deriva entre esquema desplegado y esquema versionado
- [x] Frontend servido por bind mount desde el checkout → lo restaura `git clone`
- [x] Dump de Postgres respaldado y verificado
- [x] Bucket de MinIO respaldado y verificado
- [x] Valores reales de `.env.prod` a salvo fuera del repo
- [x] Pesos de modelos: **no** hay pesos que vivan solo en el disco del servidor.
      Verificado contenedor por contenedor: el worker de pose descarga
      `pose_landmarker_full.task` a `/tmp/jupiter-pose/models/` en tiempo de ejecución
      (efímero, se vuelve a bajar); whisper/prosody/scoring no guardan pesos locales
      (whisper transcribe por API — de ahí `GROQ_API_KEY` con `whisper-large-v3` como
      fallback). Ningún contenedor monta pesos del host
- [x] Runbook de redespliegue en frío escrito y contrastado contra la realidad
- [x] Sin cron ni unidades systemd propias de jupiter (aparte del Caddy compartido)
