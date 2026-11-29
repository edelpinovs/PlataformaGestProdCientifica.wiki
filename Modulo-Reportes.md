# Vigencias y reportes (M7)

**Estado: completo** · RF-026 a 030 (5/5 con su issue cerrado) · liberación del SDD: **30 de noviembre**, con congelamiento de funcionalidades ese día · responsable I8, con apoyo de I1 · código en `src/app/reportes/` y `src/modules/reportes/` · acceso: Administrador y Coordinación.

Es el módulo que **depende de todos los demás**. Ya están el semáforo, el reporte de convocatoria anual, la matriz para acreditación, el reporte completo, los resultados de publicaciones y la exportación a Excel y PDF. Esta página conserva la descripción de noviembre; su detalle se actualiza en la siguiente fase.

| RF | Qué pide | Issue |
|---|---|---|
| **RF-026** | Calcular periódicamente el **semáforo** (verde, amarillo, rojo) de cada distinción SNII, PRODEP o CA | #31 |
| **RF-027** | Filtrar el listado de **vencimientos proyectados** | #32 |
| **RF-028** | **Reporte de Convocatoria Anual**: vigentes, nuevos ingresos, promociones y más | #33 |
| **RF-029** | **Matriz de Profesores para Acreditación**, filtrable por departamento o programa educativo | #34 |
| **RF-030** | **Exportar** cualquier reporte a Excel (.xlsx) o PDF | #35 |

## Semáforo (regla propuesta)

Calculado a partir de la **fecha de fin**, en cada consulta (sin proceso aparte):

| Color | Cuándo |
|---|---|
| 🔴 **Rojo** | La vigencia ya venció |
| 🟡 **Amarillo** | Vence dentro de los próximos **12 meses** (`MESES_AVISO`) |
| 🟢 **Verde** | Vence en más de 12 meses |

Los 12 meses son una **propuesta pendiente de confirmar con la Coordinación** (plan, §8 punto 5). Código y pruebas: `src/modules/reportes/semaforo.ts`.

## Exportación

El plan prevé un servicio común de exportación: **ExcelJS** para `.xlsx` y **@react-pdf/renderer** para PDF (ninguna necesita navegador en el servidor). Ya existe `src/modules/reportes/unificado.ts`, que genera el libro Excel del reporte multifuente de producción con tres hojas: *Reporte unificado*, *Publicación-Profesor* y *Resumen por profesor*; su alcance está por acordar (D-210).

## Dudas del SDD que afectan a este módulo

- «Proyectos activos» de la Matriz de Acreditación (CU-015 b) no tiene módulo ni RF: fuera de alcance o campo de texto libre.
- Umbral del semáforo amarillo (arriba).
- Regla del Candidato y «renovaciones consolidadas sucesivas» (RF-008 y RF-010), de las que dependen los conteos.

Ver también: [Plan y cronograma](Plan-y-cronograma) · [Estado y seguimiento](Estado-y-seguimiento).
