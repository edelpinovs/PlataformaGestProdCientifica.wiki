# Reconocimientos SNII y PRODEP (M3)

**Estado: parcial** · RF-007 a 011 (1/5) · liberación del SDD: 26 de octubre · responsable I3 · código en `src/app/reconocimientos/` y `src/modules/reconocimientos/` · acceso: Administrador y Coordinación.

| RF | Qué pide | Estado |
|---|---|---|
| **RF-007** | Registrar el reconocimiento SNII de un profesor (nivel, tipo de participación, resultado, inicio y fin) | ✅ Hecho |
| **RF-008** | Un «Candidato» no puede registrar una renovación en el mismo nivel | ⏳ Pendiente (#13) |
| **RF-009** | Registrar Perfil Deseable PRODEP solo a profesores con las condiciones del SDD | ⏳ Pendiente (#14) |
| **RF-010** | Calcular automáticamente la vigencia PRODEP (3 años y casos de renovación) | ⏳ Pendiente (#15) |
| **RF-011** | Rechazar un periodo PRODEP que se traslape con otro | ⏳ Pendiente (#16) |

`/reconocimientos` mantiene el título «SNII y PRODEP»; PRODEP aparece como «Próximamente» hasta que exista su pantalla (D-105).

## Reglas vigentes

| Regla | Decisión |
|---|---|
| **Niveles SNII:** Candidato, Nivel 1, 2, 3, Emérito y No aprobado. **Tipos de participación:** nuevo ingreso, renovación, reingreso no vigente | Esquema |
| **Resultado:** Aprobado, No aprobado o En reconsideración | Esquema |
| **Un profesor no tiene dos periodos que se traslapen.** SNII y PRODEP usan la misma función `hayTraslape` (días inclusivos); la regla de RF-011, que solo habla de PRODEP, se extiende a SNII | D-103 |
| **Un periodo «No aprobado» no otorga vigencia:** no cuenta ni se revisa para el traslape. Cuenta el resultado guardado, no el nivel (un «No aprobado» en reconsideración sí cuenta). *Falta corregirlo en el código* | D-104 |
| **PRODEP vigente** = dictamen Aprobado y vigencia que cubre el día de hoy (día UTC) | D-101 |
| **El CVU** solo contiene dígitos; reemplazar el CVU de un profesor pide confirmación | D-106 |
| **Un reconocimiento que forma parte de un resultado oficial de convocatoria** no se edita ni se elimina | D-107 |

## Pendientes de acordar

- **D-201** Respaldo en la base contra el traslape (restricción de exclusión de rangos de Postgres); cambiaría el esquema.
- **D-205** Hay tres copias de la regla «PRODEP activo» (`tieneProdepActivo`, `src/lib/inicio.ts` y la futura `tiene_prodep_activo()`); unificarlas aquí.
- Paginación, búsqueda y orden del listado «Reconocimientos registrados» (issue #111) y alta de SNII en modal (#185).

## De quién depende

M3 entrega `vigencia_actual()` y `tiene_prodep_activo()` a Cuerpos académicos, Convocatorias y Reportes. Mientras no estén, Cuerpos académicos usa su propia copia (D-205). El semáforo de [Reportes](Modulo-Reportes) lee las fechas de fin de estos periodos.

Ver también: [Modelo de datos](Modelo-de-datos) · [Decisiones](Decisiones).
