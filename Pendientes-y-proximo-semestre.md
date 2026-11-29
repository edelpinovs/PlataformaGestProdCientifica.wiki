# Pendientes y próximo semestre

Corte: <!-- cifra:fecha -->29 de noviembre de 2026<!-- /cifra -->. La lista viva está en los [issues abiertos](https://github.com/edelpinovs/PlataformaGestProdCientifica/issues) (<!-- cifra:issuesAbiertos -->12<!-- /cifra --> hoy) y en los [hitos](https://github.com/edelpinovs/PlataformaGestProdCientifica/milestones); esta página los agrupa y dice **qué frena a cada uno**. Si algo contradice a GitHub, manda GitHub.

Los <!-- cifra:rfTotal -->30<!-- /cifra --> requisitos funcionales del SDD ya tienen su issue cerrado. Lo que queda son mejoras, datos reales y decisiones.

## Hito «Inicio de semestre 3» (5 de enero de 2027)

Pendientes que no entraron en la entrega del 29 de noviembre.

| Issue | Qué es | Qué lo frena |
|---|---|---|
| #280 | Parámetros globales del sistema (umbral del semáforo de vigencias y límites de carga) | Acordar con los dueños de Reportes y Convocatorias que lean sus valores de la tabla; fijar valores iniciales y rangos. Sin lector sería un control que no hace nada |
| #279 | Control del escaneo desde Administración | El escaneo por departamento lo agrega Producción en su formulario; falta decidir cómo comprobar Storage y las fuentes externas sin que un permiso dé un falso «no responde». Cancelar y reintentar ya están |
| #458 | Sugerencias o autocompletado en la búsqueda de los listados (D-308) | Decisión de equipo: afecta a todos los listados. No se implementa hasta decidirlo |
| #42 | Proyecto de Supabase de producción (D-219) | Hoy producción y desarrollo comparten proyecto y base. Hay que crear el proyecto de producción, aplicar las migraciones y separar las variables |

## Administración

| Issue | Estado |
|---|---|
| #277 Bitácora de auditoría | Completa: función compartida, todos los módulos, filtro por periodo y rango libre. Falta solo cerrar el issue |
| #278 Reglas de calidad | Faltan los **homónimos sin resolver**: Validación debe exponer su regla para reutilizarla sin duplicarla |
| #282 Revisión con sesión real | Falta Invitar usuario, COORDINADOR en vivo, el tema claro de varias pantallas, las descargas con tamaños y tiempos en Vercel y un teléfono real |

## Datos reales y cuerpos académicos

| Issue | Qué falta |
|---|---|
| #358 PRODEP: importar los Perfiles Deseables reales | Falta el tipo de solicitud de algunos perfiles, que debe confirmar el cliente |
| #359 Cuerpos académicos: importar los reales con integrantes y LGAC | Depende de las fases anteriores de la [importación](Importacion-de-datos-reales) |
| #260 Cuerpos académicos: historial | El historial de altas, bajas y cambios de líder ya se integró (#490); falta revisar el issue y cerrarlo |

## Decisiones del cliente

| Issue | Qué se decide |
|---|---|
| #256 | PRODEP: agregar el estado «En espera de resultado» (primer reconocimiento) y cómo se comporta la vigencia mientras espera |
| #257 | SNII: mostrar «Reingreso vigente» en lugar de «Renovación», y si cambia solo el texto o también el valor guardado |

## Decisiones sin acordar

<!-- cifra:decisionesPendientes -->32<!-- /cifra --> de las <!-- cifra:decisiones -->145<!-- /cifra --> decisiones siguen `pendiente`. La lista completa y su origen están en [`docs/DECISIONES.md`](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/docs/DECISIONES.md) (filtra por la columna de estado) y el resumen por tema en [Decisiones](Decisiones).

## Qué hacer con un pendiente nuevo

1. Ábrelo como issue con su lista *Terminado cuando*.
2. Si depende de otro módulo o del cliente, anótalo en el issue como bloqueo y regístralo en `docs/DECISIONES.md` como `pendiente`.
3. Asígnalo al hito que corresponda; los que no caben en la entrega pasan al siguiente.

Ver también: [Estado y seguimiento](Estado-y-seguimiento) · [Plan y cronograma](Plan-y-cronograma) · [Administración](Modulo-Administracion).
