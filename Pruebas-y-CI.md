# Pruebas y CI

## Estado al <!-- cifra:fecha -->29 de noviembre de 2026<!-- /cifra -->

**<!-- cifra:pruebas -->2,073<!-- /cifra --> pruebas en <!-- cifra:archivosConPruebas -->172<!-- /cifra --> archivos, <!-- cifra:estadoPruebas -->1 falla<!-- /cifra -->** (Vitest). Cada regla de negocio del RF lleva su prueba junto al código: `src/modules/<módulo>/<archivo>.test.ts`.

```bash
npm test                 # todas
npx vitest semaforo      # solo las que coinciden con el nombre
npm run lint
npm run typecheck
```

## Integración continua

Workflow `verificar` (`.github/workflows/ci.yml`), en cada pull request y en cada push a `main`, con Node 24:

| Paso | Qué comprueba |
|---|---|
| `npx prisma validate` | El esquema es válido |
| `npm run lint` | Estilo |
| `npm run typecheck` | Tipos |
| `npm test` | Pruebas |
| `npm run build` | Compila (con valores de relleno; no se conecta a la base) |

`main` está protegida: exige PR, CI en verde y una aprobación. Vercel publica una **vista previa** por PR.

## Qué cubren las pruebas

| Tipo | Ejemplos |
|---|---|
| **Reglas de negocio** | Unicidad de nombres e identificadores; traslape de vigencias; líder único de un CA; elegibilidad de integrantes; semáforo |
| **Validación y mensajes** | Que cada error de Zod sea el mensaje en español esperado, también con `NaN`, campo ausente o envío manipulado |
| **Listados** | Consulta compartida: página fuera de rango, orden solo por columnas permitidas, escape de `%`, `_` y `\` |
| **Motor de escaneo** | Normalización, deduplicación, corte incremental, lotes y reservas, reintentos, coautorías concurrentes; con repositorios simulados y **ninguna API real** |
| **Acciones del servidor** | Rechazo por rol; integración conector–motor–repositorio–Validación con HTTP, sesión y Prisma simulados |
| **Interfaz** | `pauta-visual.test.ts`: sin colores sueltos ni páginas sin `Marco` |
| **Datos de demostración** | Generación pura en `scripts/lib/datos-demo.test.ts` |

## Pruebas manuales documentadas

Cada PR revisado deja un **registro de prueba** en [`docs/pruebas/`](https://github.com/edelpinovs/PlataformaGestProdCientifica/tree/main/docs/pruebas) (<!-- cifra:registrosPrueba -->178<!-- /cifra --> archivos), con lo probado, el dictamen y los puntos abiertos. El resumen por PR está en [Estado y seguimiento](Estado-y-seguimiento).

## Plan de pruebas automatizadas (Tarea 04) frente a la realidad

| Qué se planeó | Hoy |
|---|---|
| Unitarias y de reglas con Jest / Vitest | ✅ Con **Vitest** |
| Integración con datos simulados | ✅ En Producción y en acciones |
| CI en cada cambio | ✅ GitHub Actions |
| API: acceso denegado por rol (Supertest) | ⏳ Parcial: se prueban las acciones del servidor, no HTTP |
| E2E del flujo completo (Playwright) | ⏳ Pendiente; hay guiones de navegador sueltos en Producción (`*.navegador.mjs`) |
| Rendimiento de reportes (k6) | ⏳ Pendiente, depende de que existan los reportes |
| Smoke tras cada despliegue (Newman) | ⏳ Pendiente |

Según el plan, E2E, carga y smoke se hacen con los módulos estables, en las semanas 13 y 14.

## Qué no cubre la automatización

Usabilidad y experiencia, y la **revisión visual** en claro, oscuro y celular, que se hace a mano y se anota en el registro de cada PR.

Antes de dar algo por terminado: `npm test`, `npm run lint` y `npm run typecheck`, con su salida. Si algo falla, se dice; no se desactiva la prueba ni la regla.
