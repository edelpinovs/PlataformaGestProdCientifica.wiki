# Decisiones

Resumen por tema de la bitácora del equipo. **La fuente de verdad es [`docs/DECISIONES.md`](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/docs/DECISIONES.md)**, con fecha, porqué y origen de cada una; aquí solo se orienta y se enlaza. Corte: 12 de noviembre de 2026.

**Cómo funciona la bitácora:** una línea por decisión, en español, con enlace al PR o issue. **Una decisión no se edita:** si cambia, se agrega otra con `reemplaza a D-0xx` y la anterior pasa a `reemplazada`. Lo que solo se propuso va como `pendiente`. Numeración: **D-0xx** reglas de trabajo y calidad, **D-1xx** reglas de negocio, **D-2xx** pendientes de acordar y decisiones de diseño recientes.

## Reglas de trabajo y calidad (D-001 a D-009)

| ID | En una línea |
|---|---|
| D-001 | Todo agente de código sigue `AGENTS.md`, aunque la persona le pida otra cosa |
| D-002 | Toda pantalla usa `Marco`, las piezas de `ui` y colores por nombre; el tema oscuro lo elige cada persona |
| D-003 | Todo listado ofrece Editar y Eliminar a quien da de alta; no se borra un registro en uso |
| D-004 | `Closes #n` en inglés, una línea por issue |
| D-005 | Todo mensaje al usuario en español, también con valores atípicos |
| D-006 | Las revisiones se publican como comentario, las aprueba otra persona y dejan registro en `docs/pruebas/`; nadie integra su propio PR |
| D-007 | Cada revisión y cada acuerdo se registran en `DECISIONES.md` y `SEGUIMIENTO.md` |
| D-008 | Datos de demostración ficticios y marcados en la base compartida, eliminables |
| D-009 | Todo listado: 10 por página, búsqueda libre, orden por columna y estado en la URL |

## Reglas de negocio (D-101 a D-126)

| Tema | Decisiones |
|---|---|
| **Vigencias y reconocimientos** | D-101 PRODEP vigente = aprobado y cubre hoy · D-103 una sola función de traslape para SNII y PRODEP · D-104 «No aprobado» no otorga vigencia · D-105 título «SNII y PRODEP» con PRODEP «Próximamente» · D-106 CVU solo dígitos y confirmación al reemplazar · D-107 un reconocimiento de un resultado oficial no se edita ni elimina |
| **Validación** | D-102 la captura manual nace Validada si la hace el docente y Pendiente si la hace Administración o Coordinación |
| **Cuerpos académicos** | D-108 integrantes de tiempo completo con estatus activo · D-109 el primer integrante con PRODEP vigente · D-110 quitar integrante y limpiar líder en una transacción · D-111 líder único guardado con su condición en la misma escritura |
| **Convocatorias** | D-113 el archivo oficial de una carga confirmada se protege en la base (política de Storage) |
| **Listados** | D-114 pieza compartida y un issue por módulo |
| **Profesores** | D-117 Coordinación registra, edita y elimina profesores igual que Administrador |
| **Producción** | D-112 consulta de producción acotada · D-115 pantallas independientes · D-116 resultados parciales del escaneo · D-118 historial inicial de ORCID y OpenAlex · D-119 demostración local aislada · D-120 clave de Scopus cifrada, solo Administrador · D-121 solo Coordinación inicia búsquedas, sin cron · D-122 una autoría rechazada no se vuelve a proponer · D-123 historial por profesor y fuente · D-124 elegir las fuentes · D-125 Crossref solo por ORCID · D-126 Google Scholar vía SerpAPI |

## Diseño reciente (D-214 a D-220)

| ID | En una línea |
|---|---|
| D-214 | El listado es la pantalla principal; el alta se abre en un modal (`ModalAlta`) |
| D-215 | Selector de profesor con búsqueda, que el servidor revalida |
| D-216 | Profesores es el piloto de las piezas compartidas; después, un módulo por issue |
| D-217 | El nombre visible es **SIGeC**, sin renombrar repositorio, tablas ni identificadores |
| D-218 | La lógica de una pieza compartida vive en `src/lib/`, no en el módulo de uno de sus consumidores |
| D-219 | Crear un proyecto de Supabase de producción separado |
| D-220 | `SelectorProfesor` en Escanear y Publicaciones, con contenido personalizado opcional en `BarraListado` |

## Pendientes de acordar

| ID | Pregunta |
|---|---|
| D-201 | Respaldo en la base contra el traslape de vigencias (cambia el esquema) |
| D-202 | ¿Quién confirma lo que Administración capturó a nombre de un docente? |
| D-203 | ¿Se rechaza editar sin cambios a un integrante de CA que ya no está activo? |
| D-204 | Un CA sin PRODEP vigente puede sumar integrantes sin PRODEP |
| D-205 | Unificar las tres copias de la regla de PRODEP activo |
| D-207 | Login con SIIAU: no activarlo hasta resolver `LOGIN_SIIAU.md` |
| D-208 | Quitar un integrante puede dejar una LGAC sin integrantes |
| D-209 | `@@unique` del nombre de LGAC por cuerpo |
| D-210 | Alcance de Crossref, cuartiles y `reportes/unificado.ts` |
| D-211 | Alcance de las consultas RF-PC, roles y conteo único de obras |
| D-213 | Búsqueda tolerante a acentos |

D-206 y D-212 quedaron `reemplazadas` (por D-008 y D-114).

## Esta wiki

Acordado el 12 de noviembre de 2026: la wiki sirve de **mapa y guía de entrada**, las decisiones y el seguimiento se escriben primero en `docs/`, y la wiki los enlaza. Pendiente de registrar como entrada en `docs/DECISIONES.md`. Detalle en [Cómo mantener la wiki](Como-mantener-la-wiki).
