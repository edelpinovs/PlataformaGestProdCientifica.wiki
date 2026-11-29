# SIGeC · Plataforma de Gestión de la Producción Científica (PGPC)

Plataforma web para gestionar la producción científica y los reconocimientos (**SNII**, **PRODEP**, **Cuerpos Académicos**) del profesorado investigador de CUValles, UdeG. Se construye según el documento de diseño **PGPC-SDD-V4-2026** (30 requisitos funcionales, 5 no funcionales, 15 casos de uso). En la interfaz se muestra con el nombre **SIGeC** (Sistema Integral de Gestión Científica); el repositorio y las tablas conservan el nombre PGPC.

- **Sitio:** https://plataforma-gest-prod-cientifica.vercel.app
- **Código:** https://github.com/edelpinovs/PlataformaGestProdCientifica
- **Tareas:** [Issues](https://github.com/edelpinovs/PlataformaGestProdCientifica/issues), uno por requisito (RF)

> **Cómo se usa esta wiki.** Es un mapa y una guía de entrada. Las fuentes de verdad viven en el repositorio y pasan por pull request: [`docs/DECISIONES.md`](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/docs/DECISIONES.md), [`docs/SEGUIMIENTO.md`](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/docs/SEGUIMIENTO.md), [`AGENTS.md`](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/AGENTS.md) y [`docs/`](https://github.com/edelpinovs/PlataformaGestProdCientifica/tree/main/docs). Si algo de aquí contradice esos archivos, mandan los archivos. Ver [Cómo mantener la wiki](Como-mantener-la-wiki).

## Estado al <!-- cifra:fecha -->29 de noviembre de 2026<!-- /cifra --> (semana <!-- cifra:semana -->12<!-- /cifra --> de <!-- cifra:totalSemanas -->14<!-- /cifra -->)

| Indicador | Valor |
|---|---|
| Requisitos funcionales con su issue cerrado | **<!-- cifra:rfCerrados -->30<!-- /cifra --> de <!-- cifra:rfTotal -->30<!-- /cifra -->** |
| Issues cerrados | <!-- cifra:issuesCerrados -->136<!-- /cifra --> de <!-- cifra:issuesTotal -->148<!-- /cifra --> (<!-- cifra:issuesAbiertos -->12<!-- /cifra --> abiertos) |
| Pull requests integrados | <!-- cifra:prIntegrados -->339<!-- /cifra --> |
| Pruebas automatizadas | <!-- cifra:pruebas -->2,073<!-- /cifra --> en <!-- cifra:archivosConPruebas -->172<!-- /cifra --> archivos (<!-- cifra:estadoPruebas -->1 falla<!-- /cifra -->) |
| Decisiones registradas | <!-- cifra:decisiones -->145<!-- /cifra --> (<!-- cifra:decisionesPendientes -->32<!-- /cifra --> pendientes de acordar) |
| Integración final | **9 de diciembre de 2026** (faltan <!-- cifra:diasIntegracion -->10<!-- /cifra --> días) |

Detalle por módulo en [Estado y seguimiento](Estado-y-seguimiento).

## Empieza por aquí

| Soy… | Lee |
|---|---|
| **Coordinación o Administración** | [Guía de usuario por rol](Guia-de-usuario-por-rol) · [Preguntas frecuentes](Preguntas-frecuentes) · [Glosario](Glosario) |
| **Docente** | [Guía de usuario por rol](Guia-de-usuario-por-rol#docente) · [Validación](Modulo-Validacion) |
| **Integrante del equipo (código)** | [Primeros pasos](Primeros-pasos) · [Flujo de trabajo](Flujo-de-trabajo) · [Arquitectura y stack](Arquitectura-y-stack) |
| **Quiero saber por qué se decidió algo** | [Decisiones](Decisiones) |
| **Quiero ver el avance** | [Estado y seguimiento](Estado-y-seguimiento) · [Plan y cronograma](Plan-y-cronograma) |

## Mapa de la wiki

**Para quien usa el sistema**
- [Guía de usuario por rol](Guia-de-usuario-por-rol)
- Módulos: [Catálogos y Profesores](Modulo-Catalogos-y-Profesores) · [Reconocimientos SNII y PRODEP](Modulo-Reconocimientos) · [Cuerpos académicos](Modulo-Cuerpos-Academicos) · [Convocatorias](Modulo-Convocatorias) · [Motor de escaneo](Modulo-Motor-de-escaneo) · [Validación](Modulo-Validacion) · [Reportes](Modulo-Reportes) · [Administración](Modulo-Administracion)
- [Listados: búsqueda, orden y paginación](Listados-busqueda-orden-y-paginacion)
- [Preguntas frecuentes](Preguntas-frecuentes) · [Glosario](Glosario)

**Para el equipo de desarrollo**
- [Primeros pasos](Primeros-pasos) · [Flujo de trabajo](Flujo-de-trabajo) · [Arquitectura y stack](Arquitectura-y-stack)
- [Modelo de datos](Modelo-de-datos) · [Permisos y roles](Permisos-y-roles) · [Base de datos compartida](Base-de-datos-compartida)
- [Pauta visual y componentes](Pauta-visual-y-componentes) · [Pruebas y CI](Pruebas-y-CI) · [Operación y despliegue](Operacion-y-despliegue)
- [Importación de datos reales](Importacion-de-datos-reales)

**Memoria del proyecto**
- [Decisiones](Decisiones) · [Estado y seguimiento](Estado-y-seguimiento) · [Plan y cronograma](Plan-y-cronograma) · [Pendientes y próximo semestre](Pendientes-y-proximo-semestre) · [Presentaciones de avance](Presentaciones-de-avance)

## Reglas que valen en toda la wiki

- Repositorio y wiki son **públicos**: aquí no van valores de `.env`, claves, enlaces de invitación ni datos reales de profesores. Solo datos ficticios.
- Solo **usuarios de GitHub y roles (I1 a I8)**, nunca nombres ni datos personales.
- Todo en español.
