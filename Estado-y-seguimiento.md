# Estado y seguimiento

Corte: **12 de noviembre de 2026** (semana 9 de 14, 27 días a la integración del 9 de diciembre). La fuente detallada es [`docs/SEGUIMIENTO.md`](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/docs/SEGUIMIENTO.md); los registros de cada prueba están en [`docs/pruebas/`](https://github.com/edelpinovs/PlataformaGestProdCientifica/tree/main/docs/pruebas).

## Cifras

| Indicador | Valor |
|---|---|
| RF con su issue cerrado | **18 de 30** (60 %) |
| Issues cerrados | 53 de 78 |
| Pull requests integrados | 115 |
| Pruebas automatizadas | 768 en 66 archivos, en verde |
| Tiempo transcurrido (8 sep → 9 dic) | ≈ 70 % |

## Avance por módulo

| Módulo | Responsable | RF | Liberación del SDD | Cerrados | Situación |
|---|---|---|---|:-:|---|
| [M1 Catálogos](Modulo-Catalogos-y-Profesores) | I1 | 001–003 | 5 oct | 3/3 | ✅ Completo |
| [M2 Profesores](Modulo-Catalogos-y-Profesores) | I2 | 004–006 | 5 oct | 3/3 | ✅ Completo |
| [M3 Reconocimientos](Modulo-Reconocimientos) | I3 | 007–011 | 26 oct | 1/5 | 🔴 Atrasado: falta PRODEP (RF-008 a 011) |
| [M4 Cuerpos académicos](Modulo-Cuerpos-Academicos) | I4 | 012–015 | 26 oct | 4/4 | ✅ Completo |
| [M5 Convocatorias](Modulo-Convocatorias) | I5 | 016–019 | 9 nov | 1/4 | 🔴 En riesgo: falta leer, cruzar y previsualizar |
| [M6 Motor de escaneo](Modulo-Motor-de-escaneo) | I6 | 020–022 | 23 nov | 3/3 | ✅ Completo |
| [M6 Validación](Modulo-Validacion) | I7 | 023–025 | 23 nov | 3/3 | ✅ Completo, adelantado |
| [M7 Reportes](Modulo-Reportes) | I8 | 026–030 | 30 nov | 0/5 | 🟡 Por iniciar |

## Riesgos y desviaciones

| Riesgo | Nivel | Qué se hace |
|---|---|---|
| PRODEP (RF-008 a 011) sin avance; debía liberarse el 26 oct | Alto | Ya existe la función de traslape compartida con SNII; se prioriza en el sprint 4 |
| Ingesta (RF-017 a 019) vencida el 9 nov | Alto | La carga a Storage y su protección ya están; apoyo de I2 como indica el plan, con archivos de muestra |
| Reportes (RF-026 a 030) sin iniciar y dependen de todo | Medio | Las vigencias SNII y los datos demo ya existen; el semáforo solo necesita fechas de fin |
| Scopus: clave maestra en Vercel y prueba con una clave real | Medio | ORCID y OpenAlex funcionan sin ella |
| Revisión visual de varios módulos y 11 decisiones sin acordar | Medio | Revisión en claro, oscuro y celular; acordar antes del congelamiento del 30 nov |
| Producción y desarrollo comparten proyecto de Supabase (#42) | Medio | Crear el proyecto de producción antes del despliegue final |

## Calidad de las revisiones

Cada PR revisado tiene una fila en `SEGUIMIENTO.md` con **dictamen** (*Aprobado*, *Aprobado con comentarios*, *Solicitar cambios*, *Sin revisar*), puntos abiertos, enlace al registro y estado. Hay casos de PR integrados **sin revisión independiente** (la pieza compartida de listados, #117, y el piloto de Profesores, #194); quedan anotados como pendientes de revisión posterior.

## Pendientes del grupo (resumen)

- Revisión visual de varios módulos en claro, oscuro y celular, y paginación de los listados que faltan (SNII #111, Convocatorias #113, Validación #115).
- Migración del alta a modal en Catálogos, Reconocimientos, Cuerpos académicos y Validación (#184 a #187).
- Decisiones **D-201 a D-213** sin acordar ([Decisiones](Decisiones)).
- Producción: fuentes por omisión del formulario (#188), menores de los #172 a #174 (#189), datos reales de Crossref y Scholar, retirar `CRON_SECRET` de Vercel.
- Infraestructura: proyecto de Supabase de producción (#42).
- Resolver con la Coordinación los huecos del SDD (#5).

Para el detalle y los responsables, ver la tabla *Pendientes del grupo* de `SEGUIMIENTO.md`.
