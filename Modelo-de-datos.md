# Modelo de datos

Fuente de verdad: [`prisma/schema.prisma`](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/prisma/schema.prisma) (**<!-- cifra:modelos -->26<!-- /cifra --> modelos**). Esta página es un mapa; al cambiar el esquema, actualízala (ver [Cómo mantener la wiki](Como-mantener-la-wiki)). Corte: <!-- cifra:fecha -->29 de noviembre de 2026<!-- /cifra -->. El diagrama de abajo muestra los modelos principales de noviembre; faltan los más recientes (bitácora, invitaciones, áreas y subáreas, historiales). Se completa en la siguiente fase de la actualización de la wiki.

## Diagrama

```mermaid
erDiagram
    Division ||--o{ Departamento : tiene
    Departamento ||--o{ Profesor : adscribe
    Departamento ||--o{ ProgramaEducativo : agrupa
    Departamento ||--o{ CuerpoAcademico : alberga
    GradoCientifico ||--o{ Profesor : tiene
    ProgramaEducativo }o--o{ Profesor : cursa
    Perfil |o--o| Profesor : cuenta
    Profesor ||--o{ ReconocimientoSnii : tiene
    Profesor ||--o{ ReconocimientoProdep : tiene
    Convocatoria ||--o{ ReconocimientoSnii : origina
    Convocatoria ||--o{ ReconocimientoProdep : origina
    Convocatoria ||--o{ ParticipacionConvocatoria : registra
    Convocatoria ||--o{ CargaResultados : recibe
    Profesor ||--o{ ParticipacionConvocatoria : participa
    CuerpoAcademico ||--o{ IntegranteCa : integra
    Profesor ||--o{ IntegranteCa : es
    CuerpoAcademico |o--o| Profesor : lider
    CuerpoAcademico ||--o{ Lgac : define
    Lgac }o--o{ Profesor : cultiva
    Publicacion ||--o{ Autoria : tiene
    Profesor ||--o{ Autoria : firma
    Profesor ||--o{ CorteEscaneo : "corte por fuente"
```

Tablas sin relaciones: `Job` (trabajos en segundo plano) y `ConfiguracionScopus` (clave institucional cifrada).

## Por módulo

| Módulo | Tablas | Notas |
|---|---|---|
| **Acceso** | `Perfil` | Vincula la cuenta de Supabase con el rol (`ADMINISTRADOR`, `COORDINADOR`, `DOCENTE`) y, opcionalmente, con un `Profesor` |
| **M1 Catálogos** | `GradoCientifico`, `Division`, `Departamento`, `ProgramaEducativo` | Departamento pertenece a una División (obligatoria) |
| **M2 Profesores** | `Profesor` | Únicos: `codigo`, `correo`, `cvu`, `orcid`, `scopusId`, `scholarId`. Guarda `nombreNormalizado` para el cruce de listados |
| **M3 Reconocimientos** | `ReconocimientoSnii`, `ReconocimientoProdep` | Fechas `inicio` y `fin` (tipo fecha); índice por `fin`. El traslape se valida en `src/modules/reconocimientos` |
| **M4 Cuerpos académicos** | `CuerpoAcademico`, `IntegranteCa`, `Lgac` | `clave` única. `liderId` da el líder único. Borrar un CA arrastra (`Cascade`) integrantes y LGAC, por eso la aplicación no deja borrar uno que los tenga |
| **M5 Convocatorias** | `Convocatoria`, `ParticipacionConvocatoria`, `CargaResultados` | `Convocatoria` única por programa y año. `CargaResultados` guarda la ruta del archivo en Storage, el estado y el balance (JSON) |
| **M6 Producción** | `Publicacion`, `Autoria`, `CorteEscaneo` | `doi` único; índice GIN `gin_trgm_ops` sobre el título normalizado; `Autoria` con clave compuesta publicación–profesor; `CorteEscaneo` con clave profesor–fuente |
| **Transversal** | `Job`, `ConfiguracionScopus` | `Job`: tipo, estado, avance, total y datos JSON |

## Enumeraciones

| Enumeración | Valores |
|---|---|
| `Rol` | ADMINISTRADOR, COORDINADOR, DOCENTE |
| `TipoContratacion`, `Genero` | Ver el esquema |
| `EstatusLaboral` | ACTIVO, LICENCIA, BAJA_TEMPORAL, BAJA_POSDOCTORAL, TRASLADADO |
| `NivelSnii` | CANDIDATO, NIVEL_1, NIVEL_2, NIVEL_3, EMERITO, NO_APROBADO |
| `TipoParticipacionSnii` | NUEVO_INGRESO, RENOVACION, REINGRESO_NO_VIGENTE |
| `TipoSolicitudProdep` | PRIMER_RECONOCIMIENTO, RENOVACION |
| `ResultadoDictamen` | APROBADO, NO_APROBADO, EN_RECONSIDERACION |
| `NivelConsolidacion` | EN_FORMACION, EN_CONSOLIDACION, CONSOLIDADO |
| `ProgramaConvocatoria` | SNII, PRODEP |
| `EstadoCarga` | PROCESANDO, EN_REVISION, CONFIRMADA, FALLIDA |
| `TipoPublicacion` | ARTICULO, LIBRO, CAPITULO, MEMORIA_CONGRESO, REGISTRO_SOFTWARE, PATENTE, OTRO |
| `FuentePublicacion` | ORCID, SCOPUS, OPENALEX, GOOGLE_SCHOLAR, CROSSREF, MANUAL |
| `EstadoAutoria` | PENDIENTE, VALIDADA, RECHAZADA |
| `EstadoJob` | PENDIENTE, EN_PROCESO, COMPLETADO, FALLIDO |

## Garantías en la base (RNF-004)

- **Unicidad exacta** de DOI, código de profesor y demás identificadores con `@unique`; la aplicación además las comprueba y captura `P2002`.
- **Similitud de títulos** con `pg_trgm` (`similarity()` ≥ 0.90), resuelta en la aplicación con revisión humana: la base solo garantiza la unicidad exacta del título normalizado (plan, §8 punto 7).
- **RLS activo en todas las tablas**; `npm run db:nueva-migracion` lo agrega a cada tabla nueva. La Data API de Supabase está desactivada.

## Pendientes que cambiarían el esquema

- **D-201** Restricción de exclusión de rangos contra traslapes de vigencia.
- **D-209** `@@unique([cuerpoId, nombre])` en `Lgac`.
- **D-213** Búsqueda sin acentos (extensión `unaccent` o una columna normalizada).

Para cambiar el modelo, ver [Base de datos compartida](Base-de-datos-compartida).
