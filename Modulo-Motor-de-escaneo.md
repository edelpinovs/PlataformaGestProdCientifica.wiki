# Motor de escaneo (M6)

**Estado: completo en requisitos** · RF-020 a 022 (3/3) · liberación del SDD: 23 de noviembre · responsable I6 · código en `src/app/produccion/` y `src/modules/produccion/` · acceso: Administrador y Coordinación (con diferencias, abajo).

Extrae la producción científica de los profesores desde fuentes externas, la **deduplica** y la deja como **autorías pendientes** para que [Validación](Modulo-Validacion) las confirme.

| RF | Qué hace |
|---|---|
| **RF-020** | Escaneo de las fuentes externas, por lotes y con avance guardado |
| **RF-021** | No duplicar publicaciones: por **DOI normalizado** y, si no hay, por **similitud de título** (trigramas, ≥ 0.90) |
| **RF-022** | Si la publicación ya existe, asociar al nuevo profesor como **coautor** sin duplicar la obra |

## Pantallas

| Ruta | Para qué |
|---|---|
| `/produccion` | Resumen |
| `/produccion/escaneo` | Elegir fuentes y profesor, iniciar o continuar la búsqueda, ver el avance |
| `/produccion/publicaciones` | Consulta con búsqueda, filtros y paginación |
| `/produccion/historial` y `/produccion/continuidad` | Trabajos y cortes por profesor y fuente, y por dónde continuar |
| `/produccion/configuracion` | Clave institucional de Scopus (**solo Administrador**) |

## Fuentes (D-124)

Se elige **una, varias o todas**; las fuentes desmarcadas no se consultan y el trabajo conserva su selección y procedencia.

| Fuente | Cómo se consulta |
|---|---|
| **ORCID** y **OpenAlex** | Sin clave. Sin corte previo recuperan el **historial completo** (D-118) |
| **Scopus** | Con clave institucional **cifrada con AES-256-GCM** (D-120). Requiere `SCOPUS_CLAVE_MAESTRA` en el servidor |
| **Crossref** | **Solo por ORCID** (D-125): sin ORCID queda «falta identificador», sin petición. Una búsqueda por nombre devolvió 956 636 resultados de homónimos |
| **Google Scholar** | Vía **SerpAPI** por `scholarId` (D-126); clave solo en variables de servidor, cuota gratuita de unas 100 consultas al mes |

## Cómo funciona

1. **Solo Coordinación** inicia, reintenta o continúa búsquedas manuales (D-121). **No hay cron diario**: se retiró y su ruta responde 410. Administración consulta resultados.
2. La acción responde antes de consultar las APIs, crea un `Job` con la lista de profesores activos y procesa **un profesor por ejecución**; la pantalla consulta el avance cada tres segundos.
3. Una **reserva atómica** impide que dos peticiones procesen el mismo trabajo; caduca a los diez minutos para recuperar ejecuciones interrumpidas. Abrir la pantalla muestra el trabajo pendiente y no lo ejecuta hasta pulsar *Continuar búsqueda pendiente*.
4. **Incremental:** el corte se guarda por profesor y fuente **después** de persistir los resultados. Con corte previo se reconsulta desde el año anterior para recuperar indexaciones tardías. Si una fuente falla, conserva su corte y las demás completan.
5. Un fallo de una fuente **no impide** revisar a los siguientes profesores; el trabajo termina `FALLIDO` con sus datos para reintentar.
6. Un escaneo nuevo **no reinicia** las autorías Validadas o Rechazadas. Una combinación profesor–publicación ya **rechazada no se propone otra vez**, aunque llegue de otra fuente (D-122), y se muestra aparte como «omitida por rechazo previo».

Las publicaciones de fuentes indizadas **no se eliminan ni se editan** directamente: la exclusión pasa por el estado de la autoría (Pendiente, Validada o Rechazada) y las aclaraciones por captura manual.

## Arquitectura

- **`src/modules/produccion/`**: lógica pura, sin `prisma`: conectores (`scopus`, `openalex`, `orcid`, `crossref`), normalización, deduplicación, cuartiles y el orquestador `escaneo.ts` con la interfaz `RepositorioProduccion`.
- **`src/app/produccion/repositorio.ts`**: implementación con Prisma, con `similarity()` sobre un índice GIN `gin_trgm_ops`.
- **Demostración local (D-119):** con una bandera explícita y solo en desarrollo, simula las fuentes y la persistencia **en memoria**, sin escribir en la base.

## Pendiente

- **D-210** Alcance de Crossref, cuartiles y `reportes/unificado.ts`; **D-211** alcance de las consultas RF-PC y un conteo único de obras entre Producción, Validación y Reportes.
- Fuentes por omisión del formulario y enriquecimiento de autores independiente de Crossref (#188); menores de los #172 a #174 (#189).
- Medir el rendimiento real en Vercel (la pantalla declara `maxDuration = 300`) y probar con datos reales Crossref y Scholar.
- Retirar `CRON_SECRET` de Vercel.

Ver también: [Modelo de datos](Modelo-de-datos) · [Operación y despliegue](Operacion-y-despliegue).
