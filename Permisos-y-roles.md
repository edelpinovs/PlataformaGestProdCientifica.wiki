# Permisos y roles (RNF-005)

## Roles

| Rol (`Rol` en el esquema) | Etiqueta en la interfaz |
|---|---|
| `ADMINISTRADOR` | Administrador |
| `COORDINADOR` | Coordinación de Investigación |
| `DOCENTE` | Docente |

La lista vive en `src/lib/auth/roles.ts` y debe coincidir con el enum `Rol` de `prisma/schema.prisma`. El rol de cada cuenta se guarda en la tabla `Perfil`.

## Acceso por módulo

Se declara en `src/modules/registry.ts` (campo `roles`):

| Módulo (slug) | Roles |
|---|---|
| `catalogos` | Administrador |
| `profesores` | Administrador, Coordinación |
| `reconocimientos` | Administrador, Coordinación |
| `cuerpos-academicos` | Administrador, Coordinación |
| `convocatorias` | Administrador, Coordinación |
| `produccion` | Administrador, Coordinación |
| `validacion` | Administrador, Coordinación, Docente |
| `reportes` | Administrador, Coordinación |
| `administracion` | Administrador |

Dentro de un módulo puede haber reglas más finas: **configurar Scopus** es solo de Administrador (D-120) y **iniciar, reintentar, continuar y cancelar búsquedas** es de Administrador y Coordinación (D-257, que reemplaza a D-121 en el rol; el Docente sigue sin escanear). El panel de [Administración](Modulo-Administracion) es solo del Administrador.

## Cómo se aplica

Hay tres capas, y la que cuenta es la del servidor:

1. **`src/proxy.ts`** refresca la sesión de Supabase y manda a `/login` a quien no ha iniciado sesión. Son públicas solo `/login` y `/auth`. **No valida roles.**
2. **Cada página** empieza con `await requireModulo("<slug>")` (acceso según el registro) o `await requireRol([...])` (roles explícitos) de `src/lib/auth/session.ts`.
3. **Cada Server Action** empieza igual. Una acción es un endpoint: **ocultar un botón no es seguridad**.

```ts
export async function eliminarGrado(/* … */) {
  await requireModulo("catalogos");   // primera línea, siempre
  // …
}
```

## Reglas relacionadas

- **Valida en el servidor con Zod** aunque el formulario ya valide.
- **Un Docente no ve datos de otros profesores.** Si un endpoint nuevo expone nombres, debe filtrar por rol.
- **Selector de profesor:** el servidor vuelve a validar que el profesor elegido sea elegible (D-215); un envío manipulado no se salta la regla.
- **Base de datos:** RLS activo en todas las tablas y Data API desactivada; la app no usa la llave secreta de Supabase (`SUPABASE_SECRET_KEY` solo se usa en `scripts/`).
- **Login con SIIAU:** preparado y **sin activar** (D-207); decisiones en [`docs/diseno/LOGIN_SIIAU.md`](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/docs/diseno/LOGIN_SIIAU.md).

## Agregar un módulo o cambiar quién entra

1. Edita `roles` del módulo en `src/modules/registry.ts`.
2. Asegura que **cada** página y acción del módulo llamen a `requireModulo`.
3. Agrega una prueba que verifique el rechazo de un rol sin acceso.
4. Registra el cambio en [Decisiones](Decisiones) si cambia quién puede qué.

Ver también: [Guía de usuario por rol](Guia-de-usuario-por-rol).
