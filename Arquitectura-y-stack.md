# Arquitectura y stack

## Stack

| Capa | Elección | Motivo |
|---|---|---|
| Frontend y backend | **Next.js 16** (App Router, TypeScript) | Pantallas y lógica de servidor (Server Actions y rutas) en un solo proyecto y un solo despliegue |
| Hosting | **Vercel** (plan Hobby) | Cada PR tiene URL de vista previa; `main` se despliega a producción |
| Base de datos | **Supabase** (PostgreSQL con `pg_trgm`) | Unicidad de DOI y código en la base (RNF-004); similitud de títulos (RF-021) |
| Acceso a datos | **Prisma 7** | `prisma/schema.prisma` es el modelo compartido; migraciones versionadas |
| Autenticación | **Supabase Auth** + tabla `Perfil` con el rol | Roles validados por página y acción |
| Archivos | **Supabase Storage** | Listados oficiales (RF-016) y evidencias |
| Interfaz | **Tailwind CSS** | Colores por nombre, tema claro y oscuro |
| Validación | **Zod** | Las mismas reglas en formulario y servidor |
| Excel / PDF | **ExcelJS**; **@react-pdf/renderer** (previsto) | Sin navegador en el servidor |
| Pruebas y CI | **Vitest**, GitHub Actions | Ver [Pruebas y CI](Pruebas-y-CI) |

## Por qué este stack

Somos 8 personas, con un semestre y sin presupuesto. Las razones, de [`docs/STACK.md`](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/docs/STACK.md):

1. **Un lenguaje, un proyecto.** Sin dos repositorios, dos despliegues ni un contrato de API que sincronizar; cada módulo es de punta a punta de un dueño.
2. **Supabase resuelve base de datos, login y archivos**, con el plan gratuito.
3. **Prisma da un modelo único**: si alguien cambia una columna, el CI avisa en todos los módulos que la usan.
4. **Vercel despliega solo** y da vista previa por PR.
5. **Entrar cuesta poco:** basta Node y un `.env`, sin Docker.

**«Programar doble» no ocurre con Next.js:** pantallas, lógica y consultas viven juntas. Lo que sí duplicaría es añadir un backend en Python. **Python** queda permitido solo en `scripts/` o en funciones `api/*.py` para datos y reportes, sin Prisma, con la misma validación de rol y con `pytest` y `ruff` en el CI antes del primer PR.

| Desventaja | Cómo se cubre |
|---|---|
| Next.js cambia rápido | Revisión de cada PR; quien lo abre sabe explicarlo |
| Vercel limita el tiempo por ejecución | Trabajo en lotes con avance guardado en `Job` (RNF-001) |
| Supabase gratuito pausa tras 7 días sin uso | Uso diario; revisar antes de cada demo |
| Código generado con IA | CI obligatorio, prueba documentada en `docs/pruebas/` y aprobación de otra persona |

## Estructura del código

```
prisma/
├── schema.prisma             # modelo de datos compartido
└── migrations/
src/
├── app/                      # pantallas, una carpeta por módulo
│   ├── catalogos/  profesores/  reconocimientos/  cuerpos-academicos/
│   ├── convocatorias/  produccion/  validacion/  reportes/
│   ├── login/  auth/  cuenta/  api/
├── modules/<módulo>/         # reglas de negocio puras, esquemas Zod y pruebas
├── modules/registry.ts       # módulos, responsables, roles y fechas
├── components/               # Marco, ui, listado, fila-editable, modal-alta
└── lib/                      # prisma, auth, supabase, listados, selectores
```

**Capas de un módulo:** las **reglas** viven en `src/modules/<módulo>/` como funciones puras sin Prisma, con su prueba junto al código; las **pantallas** y **Server Actions** en `src/app/<módulo>/` las llaman; el **acceso a datos** va solo con `prisma` de `@/lib/prisma`. Un ejemplo completo es el motor de escaneo: `escaneo.ts` (puro) usa la interfaz `RepositorioProduccion`, que implementa `src/app/produccion/repositorio.ts` con Prisma.

**Piezas compartidas:** la lógica vive en `src/lib/`, no en el módulo de uno de sus consumidores (D-218). Un cambio en `src/components/` o `src/lib/` se acuerda antes con el equipo.

## Trabajos en segundo plano (RNF-001)

Las funciones de Vercel tienen tiempo máximo, así que el trabajo pesado se parte en lotes con avance guardado en la tabla `Job` (`PENDIENTE`, `EN_PROCESO`, `COMPLETADO`, `FALLIDO`). El escaneo procesa **un profesor por ejecución** y es **manual** (D-121); ya no hay cron diario.

## Contratos entre módulos

| Entrega | De | Para |
|---|---|---|
| Catálogos consultables | I1 | I2, I4, I8 |
| Búsqueda de profesor por código, CVU y nombre | I2 | I5, I6 |
| `vigencia_actual()` y `tiene_prodep_activo()` | I3 | I4, I5, I8 |
| Ejecutor de tareas asíncronas con avance | I5 | I6 |
| Servicio de exportación .xlsx / PDF | I8 | I5, I7 |
| Modelos `Publicacion` y `Autoria` | I6 | I7, I8 |

Ver [Modelo de datos](Modelo-de-datos), [Permisos y roles](Permisos-y-roles) y [Operación y despliegue](Operacion-y-despliegue).
