# Cuerpos académicos (M4)

**Estado: completo** · RF-012 a 015 (4/4) · liberación del SDD: 26 de octubre · responsable I4 · código en `src/app/cuerpos-academicos/` y `src/modules/cuerpos-academicos/` · acceso: Administrador y Coordinación.

| RF | Qué hace | Pantalla |
|---|---|---|
| **RF-012** (CU-007) | Registrar un cuerpo académico con clave, nombre, nivel de consolidación (en formación, en consolidación o consolidado), área PRODEP, disciplina, departamento y años de registro y vencimiento | `/cuerpos-academicos` |
| **RF-013** (CU-008) | Asignar integrantes | `/cuerpos-academicos/[id]` |
| **RF-014** (CU-008) | Designar un único líder | `/cuerpos-academicos/[id]` |
| **RF-015** (CU-009) | Registrar líneas LGAC | `/cuerpos-academicos/[id]` |

## Reglas

| Regla | Detalle | Decisión |
|---|---|---|
| Clave única | La clave no se duplica; el vencimiento no puede ser anterior al registro | RF-012 |
| Quién puede ser integrante | Profesores de **tiempo completo** con **estatus laboral activo**. El servidor lo exige, no solo la lista del formulario | D-108 |
| PRODEP del integrante | El **primer integrante** debe tener PRODEP vigente. Después, la regla solo bloquea un cambio que quite el último PRODEP vigente, para que un CA no se atasque si el PRODEP vence | D-109 |
| Quitar a un integrante | Quitarlo y limpiar el líder van en **la misma transacción**; el mensaje avisa si era líder. También se desvincula de las LGAC | D-110 |
| Líder único | `liderId` impide más de uno; debe ser integrante. Se guarda con la condición de que siga siéndolo **dentro de la misma escritura**, no solo con una revisión previa | D-111 |
| LGAC | El nombre no se duplica dentro del mismo cuerpo; los profesores de la línea deben ser integrantes | RF-015 |
| Borrado | No se borra un CA con integrantes o LGAC (Prisma haría `Cascade`); editar y eliminar siguen la regla de listados | #59 |

El listado pagina de 10 en 10, busca en los campos visibles, ordena por columna y filtra por nivel y departamento. Las tablas de integrantes y LGAC del detalle quedan exentas porque están acotadas por cuerpo (D-114).

## Pendientes de acordar

- **D-203** ¿Se rechaza editar sin cambios a un integrante que ya no está activo? Hoy se rechaza.
- **D-204** Un CA sin PRODEP vigente puede sumar integrantes sin PRODEP; confirmar que es lo deseado.
- **D-208** Quitar a un integrante puede dejar una LGAC sin integrantes aunque el alta exige uno: ¿se avisa o se impide?
- **D-209** Respaldar en la base el nombre único de la LGAC con `@@unique([cuerpoId, nombre])` (requiere migración).
- Alta del cuerpo, integrantes y LGAC en modal (issue #186).

Ver también: [Modelo de datos](Modelo-de-datos) · [Reconocimientos](Modulo-Reconocimientos).
