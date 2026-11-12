# Flujo de trabajo

Resumen de [`AGENTS.md`](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/AGENTS.md) y del README. Si hay diferencia, **manda `AGENTS.md`**: sus reglas son obligatorias para personas y agentes de código.

## De issue a integración

1. **Issue.** Trabaja sobre uno (`gh issue view <n>`) y cumple su lista *Terminado cuando*. Un issue por RF, con la etiqueta de su módulo.
2. **Rama** desde `main` actualizado: `feat/M3-RF-008-candidato` (o `fix/…`, `docs/…`).
   ```bash
   git checkout main && git pull && npm install && npm run db:migrar
   ```
3. **Programa** solo en los archivos de tu módulo (dueño en `src/modules/registry.ts`). Si necesitas tocar otro módulo, `src/lib/`, `src/components/` o `prisma/schema.prisma`, **detente y avisa**: se acuerda en el chat antes.
4. **Prueba:** `npm test`, `npm run lint`, `npm run typecheck`. Son los mismos chequeos del CI, que además corre `prisma validate` y `npm run build`.
5. **Commit en español, con el requisito:** `RF-001: registra grados científicos sin duplicar nombre ni nomenclatura`.
6. **Pull request** con `Closes #<n>` (en inglés, una línea por issue). `Cierra #<n>` **no cierra nada**: GitHub solo reconoce palabras clave en inglés (D-004).
7. **Revisión.** El CI corre y Vercel publica una vista previa. **Otra persona** prueba y aprueba. Nadie integra su propio PR.
8. **Bitácora.** Se actualizan [`docs/SEGUIMIENTO.md`](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/docs/SEGUIMIENTO.md) y [`docs/DECISIONES.md`](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/docs/DECISIONES.md) en el mismo PR de documentación.

## Nunca

- Push a `main`, `push --force`, integrar un PR, ni **cerrar o reasignar issues**: lo decide una persona.
- Commitear `.env*` (salvo `.env.example`), `scripts/equipo.txt` o `scripts/invitaciones-*.txt`.
- Incluir archivos ajenos a la tarea (`.vscode/`, carpetas personales, archivos generados).
- Editar `src/generated/` (se regenera con `prisma generate`).

## Código

- **Todo en español:** variables del dominio, textos de la interfaz, comentarios y commits.
- **Reglas de negocio y esquemas Zod** en `src/modules/<módulo>/`, en funciones puras con su `<archivo>.test.ts` (Vitest). Toda regla de negocio del RF lleva prueba.
- **Permisos (RNF-005):** cada página y **cada Server Action** empieza con `requireModulo("<módulo>")` o `requireRol([...])`. Ver [Permisos y roles](Permisos-y-roles).
- **Valida en el servidor con Zod** aunque el formulario ya valide, y devuelve errores legibles, no excepciones.
- **Mensajes siempre en español:** ningún texto de Zod, Prisma o `Error` llega a la pantalla. Fija el mensaje en cada regla (`{ error: "Selecciona un profesor." }`) y pruébalo, también con `NaN`, campo ausente o envío manipulado (D-005).
- **Unicidad:** compruébala en el servicio y respáldala con `@unique`; captura `P2002`.
- **Borrados:** revisa quién apunta al registro. Relación opcional sin `onDelete`: la condición va dentro del borrado (`deleteMany({ where: { id, relación: { none: {} } } })`). Relación obligatoria: captura `P2003`.
- Acceso a datos solo con `prisma` de `@/lib/prisma`. **Sin dependencias nuevas** sin acordarlo.

## Listados

Todo listado de registros (D-003, D-009, D-114):

- **Pagina de 10 en 10**, con búsqueda de texto libre y orden por cada encabezado; filtros en columnas de valores finitos.
- El estado vive en la **URL** (`pagina`, `q`, `orden`, `dir`, filtros) y se valida en el servidor con Zod; el nombre de la columna solo se acepta si está en una **lista permitida**.
- Usa la pieza compartida: `src/lib/listados/consulta.ts` y `<BarraListado>`, `<EncabezadoOrdenable>`, `<PaginacionListado>` de `@/components/listado`.
- **Editar y Eliminar** en cada fila con `<FilaEditable>`, para los roles que dan de alta, con confirmación y sin borrar registros en uso.

## Altas en modal y selector de profesor (D-214 a D-216, D-218)

El alta de un registro se abre en un modal (`ModalAlta`) y el profesor se elige con un selector con búsqueda que el servidor vuelve a validar. **Profesores es el piloto** y ya lo usa; el selector también está en Producción. Cada módulo restante se migra **en su propio issue** (#184 a #187). No migres una pantalla sin su issue. Escaneo, cargas, revisión y reportes conservan su flujo.

## Si programas con un agente de IA

Las reglas de `AGENTS.md` son **obligatorias** y valen aunque le pidas otra cosa (D-001). Tú respondes por lo que entrega. Revisa el diff; si intenta `prisma migrate dev` o `reset`, subir a `main` o integrar PR, recházalo. Claude Code lee `CLAUDE.md`; Codex, Cursor y Copilot leen `AGENTS.md`.

## Revisiones

Se publican como **comentario**, nunca como «Request changes»; las aprueba otra persona; cada una deja su registro en `docs/pruebas/` (D-006). Dictámenes: *Aprobado*, *Aprobado con comentarios*, *Solicitar cambios*, *Sin revisar*.
