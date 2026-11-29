# Estado y seguimiento

Corte: **<!-- cifra:fecha -->29 de noviembre de 2026<!-- /cifra -->** (semana <!-- cifra:semana -->12<!-- /cifra --> de <!-- cifra:totalSemanas -->14<!-- /cifra -->, <!-- cifra:diasIntegracion -->10<!-- /cifra --> días a la integración del 9 de diciembre). La fuente detallada es [`docs/SEGUIMIENTO.md`](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/docs/SEGUIMIENTO.md); los registros de cada prueba están en [`docs/pruebas/`](https://github.com/edelpinovs/PlataformaGestProdCientifica/tree/main/docs/pruebas).

## Cifras

| Indicador | Valor |
|---|---|
| RF con su issue cerrado | **<!-- cifra:rfCerrados -->30<!-- /cifra --> de <!-- cifra:rfTotal -->30<!-- /cifra -->** |
| Issues cerrados | <!-- cifra:issuesCerrados -->136<!-- /cifra --> de <!-- cifra:issuesTotal -->148<!-- /cifra --> (<!-- cifra:issuesAbiertos -->12<!-- /cifra --> abiertos) |
| Pull requests integrados | <!-- cifra:prIntegrados -->339<!-- /cifra --> |
| Pruebas automatizadas | <!-- cifra:pruebas -->2,073<!-- /cifra --> en <!-- cifra:archivosConPruebas -->172<!-- /cifra --> archivos (<!-- cifra:estadoPruebas -->1 falla<!-- /cifra -->) |
| Decisiones registradas | <!-- cifra:decisiones -->145<!-- /cifra -->, de ellas <!-- cifra:decisionesPendientes -->32<!-- /cifra --> pendientes de acordar |

Para actualizar estas cifras: `npm run wiki:cifras` (ver [Cómo mantener la wiki](Como-mantener-la-wiki)).

## Avance por módulo

«Cerrados» cuenta los issues de requisito (RF) cerrados; no sustituye a la revisión visual ni a las decisiones que siguen pendientes.

| Módulo | Responsable | RF | Liberación del SDD | Cerrados | Situación |
|---|---|---|---|:-:|---|
| [M1 Catálogos](Modulo-Catalogos-y-Profesores) | I1 | 001–003 | 5 oct | 3/3 | ✅ Completo; se agregaron áreas y subáreas (#264) |
| [M2 Profesores](Modulo-Catalogos-y-Profesores) | I2 | 004–006 | 5 oct | 3/3 | ✅ Completo |
| [M3 Reconocimientos](Modulo-Reconocimientos) | I3 | 007–011 | 26 oct | 5/5 | ✅ Completo; quedan decisiones del cliente (#256, #257) y la importación real de PRODEP (#358) |
| [M4 Cuerpos académicos](Modulo-Cuerpos-Academicos) | I4 | 012–015 | 26 oct | 4/4 | ✅ Completo; quedan el historial (#260) y la importación real (#359) |
| [M5 Convocatorias](Modulo-Convocatorias) | I5 | 016–019 | 9 nov | 4/4 | ✅ Completo |
| [M6 Motor de escaneo](Modulo-Motor-de-escaneo) | I6 | 020–022 | 23 nov | 3/3 | ✅ Completo |
| [M6 Validación](Modulo-Validacion) | I7 | 023–025 | 23 nov | 3/3 | ✅ Completo |
| [M7 Reportes](Modulo-Reportes) | I8 | 026–030 | 30 nov | 5/5 | ✅ Completo |
| Administración (panel, no es del SDD) | I1 | — | — | — | ✅ Integrado (D-241); quedan #277 por cerrar y #282, #278 y los pendientes de #279 y #280 |

## Riesgos y desviaciones

| Riesgo | Nivel | Qué se hace |
|---|---|---|
| Producción y desarrollo comparten proyecto de Supabase (#42, D-219) | Alto | Crear el proyecto de producción; queda para «Inicio de semestre 3» |
| <!-- cifra:decisionesPendientes -->32<!-- /cifra --> decisiones siguen `pendiente` en [DECISIONES.md](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/docs/DECISIONES.md) | Medio | Acordarlas con el cliente y el equipo; las del cliente frenan #256, #257 y #358 |
| La revisión del panel de Administración con sesión real está incompleta (#282) | Medio | Falta la revisión de COORDINADOR, el tema claro de varias pantallas, las descargas y un teléfono real |
| Parámetros globales (#280), escaneo por departamento y estado de Storage (#279) sin implementar | Bajo | Requieren acuerdo con otros módulos; pasan a «Inicio de semestre 3» |
| Scopus: clave maestra en Vercel y prueba con una clave real | Medio | ORCID y OpenAlex funcionan sin ella |

## Calidad de las revisiones

Cada PR revisado tiene una fila en `SEGUIMIENTO.md` con **dictamen** (*Aprobado*, *Aprobado con comentarios*, *Solicitar cambios*, *Sin revisar*), puntos abiertos, enlace al registro y estado. Hay casos de PR integrados **sin revisión independiente** (la pieza compartida de listados, #117, y el piloto de Profesores, #194); quedan anotados como pendientes de revisión posterior.

## Pendientes del grupo (resumen)

- **Hito «Inicio de semestre 3»** (5 de enero de 2027): parámetros globales (#280), control del escaneo (#279), decisión sobre autocompletado en listados (#458) y proyecto de Supabase de producción (#42).
- **Administración:** cerrar #277 (bitácora completa) y terminar la revisión de #282 y las reglas de #278.
- **Datos reales:** importar PRODEP (#358) y cuerpos académicos (#359), siguiendo el procedimiento de `docs/IMPORTACION_DATOS_REALES.md`.
- **Cuerpos académicos:** historial (#260).
- **Decisiones del cliente** sobre SNII y PRODEP (#256, #257).

Para el detalle y los responsables, ver la tabla *Pendientes del grupo* de `SEGUIMIENTO.md`.
