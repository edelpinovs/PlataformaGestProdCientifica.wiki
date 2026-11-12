# Primeros pasos

Necesitas **Git**, **Node.js 24** y un editor (recomendado VS Code). Versión completa en el [README](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/README.md).

## 1. Clonar e instalar

Clona en una carpeta que **no** esté sincronizada con Google Drive, OneDrive o Dropbox (por ejemplo `C:\dev`): se atoran con las miles de dependencias de `node_modules`.

```bash
git clone https://github.com/edelpinovs/PlataformaGestProdCientifica.git
cd PlataformaGestProdCientifica
npm install
```

## 2. El archivo `.env`

Pídelo a I1 por **mensaje privado** y guárdalo en la raíz. Tiene las llaves de la base de desarrollo. **Nunca** lo subas, lo pegues en el chat del grupo, en issues, commits ni en esta wiki. `.env.example` lista los nombres de las variables, sin valores.

## 3. Arrancar

```bash
npm run dev      # http://localhost:3000
```

## 4. Entrar con tu cuenta

I1 te envía un enlace de invitación (una sola vez, caduca en 1 hora). Ábrelo, pulsa *Continuar* y define tu contraseña. Con ese correo y contraseña entras en tu máquina y en el sitio de producción.

## Comandos

| Comando | Qué hace |
|---|---|
| `npm run dev` | Arranca la aplicación |
| `npm test` | Pruebas (Vitest) |
| `npm run lint` · `npm run typecheck` | Estilo y tipos; lo mismo que el CI |
| `npm run db:migrar` | Aplica a la base las migraciones que falten |
| `npm run db:nueva-migracion -- <nombre>` | Crea una migración desde tus cambios en `schema.prisma` |
| `npm run db:seed` | Datos base (departamentos, grados) |
| `npm run db:demo` · `db:demo:contar` · `db:demo:limpiar` | Datos de demostración |
| `npx prisma studio` | Explorar la base en el navegador |

## Datos de demostración

Datos **ficticios** en la base compartida, marcados y eliminables (D-008). Requieren `DIRECT_URL` en `.env` y haber corrido `npm run db:seed`.

| Entidad | Cantidad |
|---|---|
| Profesores | 50 (con casos límite: nombre muy largo, acentos y eñe, sin departamento, sin grado) |
| Programas educativos | 6 |
| Reconocimientos SNII | 18 (vigentes, por vencer, que terminan hoy, vencidos, no aprobados, en reconsideración) |
| Reconocimientos PRODEP | 10 |
| Cuerpos académicos | 6, con 18 integrantes en total (uno sin integrantes y otro sin líder) y 10 LGAC |
| Publicaciones / autorías | 30 / 60, de los 7 tipos y 5 fuentes |

Cómo se reconoce lo demo: correo `@demo.invalid`, clave `DEMO-CA-` o `DEMO-PE-`, título que empieza con `[DEMO] `, y la convocatoria SNII de 1999. La limpieza borra solo eso, siempre con condición. Las fechas se calculan respecto del día en que se carga. Detalle en [`docs/DATOS_DEMO.md`](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/docs/DATOS_DEMO.md).

## Dónde va cada cosa

| Carpeta | Contenido |
|---|---|
| `src/app/<módulo>/` | Pantallas (Next.js App Router) |
| `src/modules/<módulo>/` | Reglas de negocio, servicios y esquemas Zod, con sus pruebas |
| `src/modules/registry.ts` | Módulos con responsable, requisitos, roles y fecha de liberación |
| `src/components/` | Piezas compartidas: `Marco`, `ui.tsx`, listados, modal de alta |
| `src/lib/` | Prisma, sesión y roles, consulta de listados, selector de profesor |
| `prisma/` | Esquema, migraciones y datos base |
| `scripts/` | Invitaciones, administrador inicial, datos de demostración |
| `docs/` | Plan, decisiones, seguimiento, pruebas y diseño |

Siguiente: [Flujo de trabajo](Flujo-de-trabajo).
