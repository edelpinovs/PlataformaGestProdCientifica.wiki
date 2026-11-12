# Ingesta de convocatorias (M5)

**Estado: parcial** · RF-016 a 019 (1/4) · liberación del SDD: **9 de noviembre** (vencida) · responsable I5, con apoyo de I2 · código en `src/app/convocatorias/` y `src/modules/convocatorias/` · acceso: Administrador y Coordinación.

La idea: Coordinación carga el **listado oficial de resultados** del SNII o PRODEP de un año; el sistema lo lee, lo cruza con el directorio de profesores, muestra un balance y, al confirmar, crea los reconocimientos.

| RF | Qué pide | Estado |
|---|---|---|
| **RF-016** (CU-010) | Cargar el archivo oficial de resultados de una convocatoria | ✅ Hecho |
| **RF-017** | Extraer del archivo CVU, código, nombre, nivel y vigencia de cada profesor | ⏳ Pendiente (#22) |
| **RF-018** | Cruzar con el directorio de profesores activos; marcar «No aprobado» a quien participó y no aparece | ⏳ Pendiente (#23) |
| **RF-019** | Pantalla de previsualización con el balance de promociones, renovaciones, nuevos ingresos y bajas, antes de confirmar | ⏳ Pendiente (#24) |

## Qué hay hoy (RF-016)

- Se carga **PDF o Excel (.xlsx)**, de hasta **50 MB** (tope del plan gratuito de Supabase Storage), para un **programa** (SNII o PRODEP) y un **año** desde 2000.
- El archivo **sube directo a Supabase Storage**, sin pasar por la función del servidor.
- Se puede **eliminar una carga que no esté confirmada**.
- **Un archivo oficial de una carga confirmada no se puede borrar**, ni desde la pantalla ni llamando a Storage directamente: la política de borrado de Storage lo impide en la base (`es_archivo_confirmado`, D-113).
- Estados de una carga: *procesando*, *en revisión*, *confirmada* o *fallida*.

## Cómo está pensado el cruce

Los listados oficiales **no traen el Código CUValles**. El plan propone cruzar por **CVU** primero y por **nombre normalizado** después; los casos dudosos se resuelven a mano en la previsualización (RF-019). «Participante» se modela con la entidad `ParticipacionConvocatoria` (plan, §8 punto 1).

## Riesgos

- El formato de los PDF cambia de un año a otro: Excel como formato principal y PDF con plantillas de extracción por convocatoria.
- RF-017 a 019 siguen sin código en `main`; es el módulo con mayor riesgo de calendario (ver [Estado y seguimiento](Estado-y-seguimiento)).

## Pendientes

- Historial de cargas: hoy solo muestra 10 y no hay forma de ver el resto (issue #113).
- Probar el borrado real contra Storage con una carga confirmada de demostración.

Ver también: [Modelo de datos](Modelo-de-datos) · [Reconocimientos](Modulo-Reconocimientos).
