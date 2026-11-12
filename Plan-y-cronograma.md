# Plan y cronograma

Fuente: [`docs/PLAN_DE_TRABAJO.md`](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/docs/PLAN_DE_TRABAJO.md), basado en **PGPC-SDD-V4-2026** (v4.0, 6 de septiembre de 2026) para un equipo de 8 integrantes. Alcance: **30 RF · 5 RNF · 15 CU**. Las fechas de liberación son las de la sección 6 del SDD; el reparto transversal y los sprints son propuesta del plan.

## Equipo (roles I1 a I8)

| Rol | Usuario de GitHub | Módulo | Rol transversal | Libera |
|---|---|---|---|---|
| I1 | @edelpinovs | M1 Catálogos (RF-001 a 003) | Líder técnico y DevOps: CI, Vercel, Supabase, autenticación y roles | 5 oct |
| I2 | @dpfuentes92 | M2 Profesores (RF-004 a 006) | Scrum master: tablero, minutas y dudas del SDD con la Coordinación | 5 oct |
| I3 | @Ared11 | M3 SNII/PRODEP (RF-007 a 011) | Reglas de vigencia | 26 oct |
| I4 | @marisleidysvazquez8293-arch | M4 Cuerpos académicos (RF-012 a 015) | QA: datos semilla y pruebas | 26 oct |
| I5 | @Grillo-de-Alambre | M5 Convocatorias (RF-016 a 019) | Trabajos en segundo plano | 9 nov |
| I6 | @irybyron | M6 Motor de escaneo (RF-020 a 022) | Integraciones externas y deduplicación | 23 nov |
| I7 | @yanetzijimeno8297 | M6 Validación (RF-023 a 025) | UX/UI: componentes compartidos | 23 nov |
| I8 | @layon-king | M7 Reportes (RF-026 a 030) | Exportación Excel/PDF y documentación de usuario | 30 nov |

Desde el 6 de octubre, **I1 apoya Reportes** e **I2 apoya Ingesta de convocatorias**, los módulos con más dependencias. Si cambia un responsable, se reasigna el issue y se actualiza `integrante` en `src/modules/registry.ts`, por PR.

## Fechas clave

| Hito | Fecha | Incluye |
|---|---|---|
| Liberación 1 | 5 oct | M1 y M2 |
| Liberación 2 | 26 oct | M3 y M4 |
| Liberación 3 | 9 nov | M5 |
| Liberación 4 | 23 nov | M6 |
| Liberación 5 | 30 nov | M7 y **congelamiento de funcionalidades** |
| **Integración final** | **9 dic** | Pruebas, manual de usuario y despliegue |

## Sprints

| Sprint | Fechas | Objetivo verificable en la demo |
|---|---|---|
| 0 | 8–21 sep | Modelo de datos y arquitectura |
| 1 | 22 sep–5 oct | Login con 3 roles, catálogos y directorio con datos semilla |
| 2 | 6–26 oct | SNII y PRODEP con sus reglas; CA con líder único y LGAC; semáforo sobre datos semilla |
| 3 | 27 oct–9 nov | Carga de un listado real, previsualización y confirmación masiva; conector ORCID con deduplicación |
| **4** | **10–23 nov** | Escaneo incremental; bandeja de validación y captura manual |
| **5** | **24–30 nov** | Reportes de Convocatoria Anual, Matriz de Acreditación y Producción en .xlsx y PDF; congelamiento |
| **6** | **1–9 dic** | Pruebas E2E, verificación de los 5 RNF, correcciones, manual de usuario y despliegue final |

Estamos en el **sprint 4**. Lo que sigue pendiente de sprints anteriores (PRODEP, ingesta de convocatorias) está en [Estado y seguimiento](Estado-y-seguimiento).

## Forma de trabajo

- **Lunes, 30 min:** planeación semanal y revisión de contratos entre módulos.
- **Diario, asíncrono:** qué hice, qué haré, qué me bloquea.
- **Cierre de sprint:** demo de 10 minutos por módulo sobre la URL de producción.
- Ver [Flujo de trabajo](Flujo-de-trabajo) para ramas, PR y revisión.

## Un RF está terminado cuando

- Cumple la redacción del RF y el flujo de su CU.
- Cada regla de negocio tiene prueba automatizada.
- Respeta permisos por rol y funciona en pantalla de celular.
- Está integrado en `main`, desplegado en Vercel y mostrado en demo.

## Huecos del SDD por cerrar con la Coordinación (issue #5)

1. ¿Quién es «participante» de una convocatoria? (RF-018 no lo modela; se agregó `ParticipacionConvocatoria`).
2. Programa Educativo no existía en los catálogos (RF-029 lo filtra); se agregó.
3. «Proyectos activos» de la Matriz de Acreditación no tiene módulo ni RF.
4. Captura manual: ¿validada o pendiente? (resuelto como D-102).
5. Umbral del semáforo amarillo (propuesta: 12 meses).
6. Regla del Candidato (RF-008) y «renovaciones consolidadas sucesivas» (RF-010).
7. Unicidad por título (RNF-004): la base garantiza solo la exacta; la similitud se revisa en la aplicación.
8. Redacción: CONAHCYT ahora es SECIHTI.
