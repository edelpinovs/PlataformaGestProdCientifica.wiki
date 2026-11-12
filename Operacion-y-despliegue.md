# Operación y despliegue

Para quien administra la infraestructura. Fuente: [`docs/OPERACION.md`](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/docs/OPERACION.md). Esta wiki **nombra** las variables y **nunca** pone sus valores.

- **Producción:** https://plataforma-gest-prod-cientifica.vercel.app
- **Vercel:** cada push a `main` despliega a producción; cada PR tiene su vista previa.
- **Supabase:** hoy un solo proyecto, compartido por desarrollo y producción (issue #42, D-219).

## Variables de entorno

| Variable | `.env` del equipo | `.env` de quien opera | Vercel |
|---|:-:|:-:|:-:|
| `DATABASE_URL` (pooler, `?pgbouncer=true`) | ✓ | ✓ | ✓ |
| `DIRECT_URL` (conexión directa) | ✓ | ✓ | |
| `NEXT_PUBLIC_SUPABASE_URL` | ✓ | ✓ | ✓ |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | ✓ | ✓ | ✓ |
| `SUPABASE_SECRET_KEY` | | ✓ | |
| `ADMIN_CORREO` · `SITIO_URL` | | ✓ | |
| `SCOPUS_CLAVE_MAESTRA` | | | ✓ |
| `SERPAPI_API_KEY` | | | ✓ |
| `CROSSREF_MAILTO` (opcional) | | | ✓ |

- `SUPABASE_SECRET_KEY` da control total sobre los usuarios: **solo se usa en `scripts/`** y no sale de la máquina de quien opera ni se envía a Vercel.
- El `.env` del equipo se entrega por un **canal privado**, nunca por el chat del grupo, issues o commits: el repositorio es público.
- `SCOPUS_CLAVE_MAESTRA` cifra la clave institucional de Scopus (AES-256-GCM). Debe estar definida en Vercel y tener **una copia segura** (confirmar que ya lo está): sin ella no se puede descifrar lo guardado (D-120). `SERPAPI_API_KEY` vive solo en variables del servidor (D-126).
- `CRON_SECRET` ya no se usa (se retiró el cron, D-121) y debe quitarse de Vercel.

## Supabase Auth (una vez por proyecto)

1. *Authentication › URL Configuration*: *Site URL* con el sitio de producción y *Redirect URLs* para `localhost:3000`, producción y las vistas previas del proyecto en Vercel. **No** usar un comodín de todo `*.vercel.app`: aceptaría como destino cualquier app alojada en Vercel.
2. **Plantillas de correo:** no se editan; `/login` acepta el enlace de las plantillas por defecto.
3. **Data API:** desactivada. La app no la usa y la llave publishable es pública; además todas las tablas tienen RLS.

## Accesos a la plataforma

Los enlaces se generan **sin enviar correo** y apuntan a `/auth/confirmar`, que muestra el botón *Continuar*: el enlace se gasta al pulsarlo, no al abrirlo. Sirve una vez y caduca en 1 hora.

| Caso | Comando |
|---|---|
| Una persona | `npm run invitar -- persona@dominio COORDINADOR` |
| Por lotes | Copia `scripts/equipo.ejemplo.txt` como `scripts/equipo.txt` (ignorado por Git), un correo por línea con rol opcional, y ejecuta `npm run invitar:lote`. Los enlaces quedan en `scripts/invitaciones-<fecha>.txt` (también ignorado) |
| Contraseñas temporales | `npm run invitar:lote -- --contrasena`: no caducan; cada persona la cambia en *Cambiar contraseña* |
| Primer administrador de un proyecto nuevo | `npm run crear-admin` (usa `ADMIN_CORREO` e imprime una contraseña temporal) |

**No uses *Invite user* del panel de Supabase:** no crea el `Perfil` con el rol. Para correos a profesores reales hará falta un SMTP propio (por ejemplo Resend).

## GitHub

- `main` protegida: PR, CI `verificar` en verde y una aprobación.
- Tablero en *Issues*: un issue por RF con etiqueta de módulo e hito por fecha de liberación; cada issue asignado a su responsable.

## Despliegue

1. Se integra el PR a `main` (con CI en verde y aprobación).
2. Vercel despliega a producción automáticamente.
3. Si el cambio trae migración, se aplica con `npm run db:migrar` (ver [Base de datos compartida](Base-de-datos-compartida)).

## Pendiente antes de la integración final

- **Proyecto de Supabase de producción separado** (issue #42): aplicarle las migraciones y crear su primer administrador.
- Definir `SCOPUS_CLAVE_MAESTRA` en Vercel y guardar su copia.
- Quitar `CRON_SECRET` de Vercel.
- Reactivar Supabase antes de cada demo: el plan gratuito pausa el proyecto tras 7 días sin uso.
- Evaluar subir la vigencia del código de un solo uso (OTP) a 24 horas.
- Si el repositorio se hiciera privado, Vercel Hobby dejaría de desplegar commits de quienes no son dueños de la cuenta.
