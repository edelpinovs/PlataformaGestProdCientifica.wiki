# Base de datos compartida

Todo el equipo desarrolla contra **una sola base de desarrollo** en Supabase. Un error ahí lo sufren los ocho. Estas reglas están en `AGENTS.md` y valen para personas y agentes de código.

## Prohibido

- `prisma migrate dev`, `prisma migrate reset` y `prisma db push`: con una base compartida pueden proponer **borrarla completa**.
- SQL `DROP`, `TRUNCATE` o `DELETE` sin `WHERE`, o cualquier comando que proponga borrar o reiniciar la base.
- **Datos reales de profesores**, en la base, en pruebas o en semillas. Solo datos ficticios.
- Agregar datos de prueba a mano en la base compartida: para eso están los [datos de demostración](Primeros-pasos#datos-de-demostración).
- Editar `src/generated/`: se regenera con `prisma generate`.

## Cómo cambiar el modelo

1. **Avisa en el chat** qué vas a cambiar, para no pisarte con alguien más.
2. Actualiza tu copia: `git pull` y `npm run db:migrar`.
3. Edita `prisma/schema.prisma`.
4. Crea la migración:
   ```bash
   npm run db:nueva-migracion -- agrega_cvu_a_profesor
   ```
   Genera el SQL en `prisma/migrations/` y activa **RLS** en cada tabla nueva. **Revisa el SQL antes de seguir**; si incluye sentencias ajenas a tu cambio o destructivas, no la apliques.
5. Aplícala con `npm run db:migrar` y súbela **en el mismo PR** que el cambio al esquema.
6. Otra persona lee el SQL en la revisión.

Tocar `prisma/schema.prisma` se acuerda antes con el equipo.

## Si una migración falla a medias

Revisa la tabla `_prisma_migrations` y resuélvelo con `npx prisma migrate resolve`. Avisa al equipo antes de tocar nada más.

## Datos de demostración

| Comando | Qué hace |
|---|---|
| `npm run db:demo` | Borra solo lo marcado como demo y lo vuelve a crear; se puede repetir |
| `npm run db:demo:contar` | Cuenta lo marcado como demo, sin escribir |
| `npm run db:demo:limpiar` | Borra únicamente lo marcado como demo |

La limpieza siempre usa condición, nunca `TRUNCATE`. Un profesor demo con cuenta de acceso no se borra.

## Un solo entorno hoy

Producción y desarrollo **comparten proyecto de Supabase** y, por tanto, los datos de demostración (D-219, issue #42). Antes del despliegue final hay que crear un proyecto de producción separado, aplicarle las migraciones y crear su primer administrador. Ver [Operación y despliegue](Operacion-y-despliegue).

Ver también: [Modelo de datos](Modelo-de-datos).
