# Modelo de datos

Fuente de verdad: [`prisma/schema.prisma`](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/prisma/schema.prisma) (**<!-- cifra:modelos -->26<!-- /cifra --> modelos**). Esta página es un mapa; al cambiar el esquema, actualízala (ver [Cómo mantener la wiki](Como-mantener-la-wiki)). Corte: <!-- cifra:fecha -->29 de noviembre de 2026<!-- /cifra -->.

## Diagrama

```mermaid
erDiagram
    Division ||--o{ Departamento : tiene
    Departamento ||--o{ Profesor : adscribe
    Departamento ||--o{ ProgramaEducativo : agrupa
    Departamento ||--o{ CuerpoAcademico : alberga
    Area ||--o{ Subarea : agrupa
    GradoCientifico ||--o{ Profesor : tiene
    ProgramaEducativo }o--o{ Profesor : cursa
    Perfil |o--o| Profesor : cuenta
    Perfil ||--o{ AccesoModulo : visita
    InvitacionPendiente |o--o| Profesor : invita
    Profesor ||--o{ ReconocimientoSnii : tiene
    Profesor ||--o{ ReconocimientoProdep : tiene
    Convocatoria ||--o{ ReconocimientoSnii : origina
    Convocatoria ||--o{ ReconocimientoProdep : origina
    Convocatoria ||--o{ ParticipacionConvocatoria : registra
    Convocatoria ||--o{ CargaResultados : recibe
    CargaResultados ||--o{ RenglonResultado : contiene
    Profesor |o--o{ RenglonResultado : coincide
    Profesor ||--o{ ParticipacionConvocatoria : participa
    CuerpoAcademico ||--o{ IntegranteCa : integra
    Profesor ||--o{ IntegranteCa : es
    CuerpoAcademico |o--o| Profesor : lider
    CuerpoAcademico ||--o{ Lgac : define
    CuerpoAcademico ||--o{ HistorialCa : registra
    Profesor ||--o{ HistorialCa : aparece
    Lgac }o--o{ Profesor : cultiva
    Publicacion ||--o{ Autoria : tiene
    Profesor ||--o{ Autoria : firma
    Profesor ||--o{ CorteEscaneo : "corte por fuente"
```

Tablas sin relaciones: `Job` (trabajos en segundo plano), `ConfiguracionScopus` (clave institucional cifrada) y `Auditoria` (bitácora; no apunta a `Perfil` a propósito, para que cambiar un perfil no altere lo ya registrado).

## Por módulo

| Módulo | Tablas | Notas |
|---|---|---|
| **Acceso** | `Perfil`, `InvitacionPendiente`, `AccesoModulo` | `Perfil` vincula la cuenta de Supabase con el rol (`ADMINISTRADOR`, `COORDINADOR`, `DOCENTE`), su estado activo y, opcionalmente, un `Profesor`. `InvitacionPendiente` guarda el correo, el rol y el profesor de una invitación hasta que el equipo la ejecuta (D-301). `AccesoModulo` cuenta las visitas de cada perfil a cada módulo |
| **Administración** | `Auditoria` | Bitácora de solo lectura: persona, módulo, acción, registro afectado y resumen. Ver [Administración](Modulo-Administracion) |
| **M1 Catálogos** | `GradoCientifico`, `Division`, `Departamento`, `ProgramaEducativo`, `Area`, `Subarea` | Departamento pertenece a una División (obligatoria). Cada Subárea pertenece a un Área y su nombre es único dentro de ella. Áreas y subáreas no se enlazan todavía a otra entidad |
| **M2 Profesores** | `Profesor` | Únicos: `codigo`, `correo`, `cvu`, `orcid`, `scopusId`, `scholarId`. Guarda `nombreNormalizado` para el cruce de listados |
| **M3 Reconocimientos** | `ReconocimientoSnii`, `ReconocimientoProdep` | Fechas `inicio` y `fin` (tipo fecha); índice por `fin`. El traslape se valida en `src/modules/reconocimientos` |
| **M4 Cuerpos académicos** | `CuerpoAcademico`, `IntegranteCa`, `Lgac`, `HistorialCa` | `clave` única. `liderId` da el líder único. Borrar un CA arrastra (`Cascade`) integrantes, LGAC e historial, por eso la aplicación no deja borrar uno que los tenga. `HistorialCa` guarda las altas, bajas de integrantes y cambios de líder con su fecha efectiva |
| **M5 Convocatorias** | `Convocatoria`, `ParticipacionConvocatoria`, `CargaResultados`, `RenglonResultado` | `Convocatoria` única por programa y año. `CargaResultados` guarda la ruta del archivo en Storage, el estado y el balance (JSON). `RenglonResultado` es cada renglón leído del archivo, con el profesor con quien coincidió y el criterio del cruce |
| **M6 Producción** | `Publicacion`, `Autoria`, `CorteEscaneo` | `doi` único; índice GIN `gin_trgm_ops` sobre el título normalizado; `Autoria` con clave compuesta publicación–profesor; `CorteEscaneo` con clave profesor–fuente |
| **Transversal** | `Job`, `ConfiguracionScopus` | `Job`: tipo, estado, avance, total y datos JSON |

## Enumeraciones

| Enumeración | Valores |
|---|---|
| `Rol` | ADMINISTRADOR, COORDINADOR, DOCENTE |
| `Genero` | M, F, PENDIENTE |
| `TipoContratacion` | TIEMPO_COMPLETO, ASIGNATURA, PENDIENTE |
| `EstatusLaboral` | ACTIVO, LICENCIA, ESTANCIA_POSDOCTORAL |
| `NivelSnii` | CANDIDATO, NIVEL_1, NIVEL_2, NIVEL_3, EMERITO, NO_APROBADO |
| `TipoParticipacionSnii` | NUEVO_INGRESO, RENOVACION, REINGRESO_NO_VIGENTE |
| `TipoSolicitudProdep` | PRIMER_RECONOCIMIENTO, RENOVACION |
| `ResultadoDictamen` | APROBADO, NO_APROBADO, EN_RECONSIDERACION |
| `NivelConsolidacion` | EN_FORMACION, EN_CONSOLIDACION, CONSOLIDADO |
| `TipoHistorialCa` | ALTA_INTEGRANTE, BAJA_INTEGRANTE, CAMBIO_LIDER |
| `OrigenParticipacion` | MANUAL, LISTADO |
| `CriterioCruce` | CVU, CODIGO, NOMBRE, MANUAL, AMBIGUO, SIN_COINCIDENCIA |
| `ProgramaConvocatoria` | SNII, PRODEP |
| `EstadoCarga` | PROCESANDO, EN_REVISION, CONFIRMADA, FALLIDA |
| `TipoPublicacion` | ARTICULO, LIBRO, CAPITULO, MEMORIA_CONGRESO, REGISTRO_SOFTWARE, PATENTE, OTRO |
| `FuentePublicacion` | ORCID, SCOPUS, OPENALEX, GOOGLE_SCHOLAR, CROSSREF, MANUAL |
| `EstadoAutoria` | PENDIENTE, VALIDADA, RECHAZADA |
| `EstadoJob` | PENDIENTE, EN_PROCESO, COMPLETADO, FALLIDO, CANCELADO |

## Garantías en la base (RNF-004)

- **Unicidad exacta** de DOI, código de profesor y demás identificadores con `@unique`; la aplicación además las comprueba y captura `P2002`.
- **Similitud de títulos** con `pg_trgm` (`similarity()` ≥ 0.90), resuelta en la aplicación con revisión humana: la base solo garantiza la unicidad exacta del título normalizado (plan, §8 punto 7).
- **`PENDIENTE` en género y tipo de contratación** marca lo que el cliente aún no entregó de los profesores importados (D-261); no se puede elegir en los formularios.
- **RLS activo en todas las tablas**; `npm run db:nueva-migracion` lo agrega a cada tabla nueva. La Data API de Supabase está desactivada.

## Pendientes que cambiarían el esquema

- **D-201** Restricción de exclusión de rangos contra traslapes de vigencia.
- **D-209** `@@unique([cuerpoId, nombre])` en `Lgac`.
- **D-213** Búsqueda sin acentos (extensión `unaccent` o una columna normalizada).

Para cambiar el modelo, ver [Base de datos compartida](Base-de-datos-compartida).
