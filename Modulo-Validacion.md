# Validación de producción (M6)

**Estado: completo en requisitos** · RF-023 a 025 (3/3) · liberación del SDD: 23 de noviembre (adelantado) · responsable I7 · código en `src/app/validacion/` y `src/modules/validacion/` · acceso: **Administrador, Coordinación y Docente**.

Es donde una persona confirma que la producción que el [motor de escaneo](Modulo-Motor-de-escaneo) atribuyó a un profesor es realmente suya.

| RF | Qué hace |
|---|---|
| **RF-023** | **Bandeja de pendientes**: lista las autorías en estado *Pendiente* para **Confirmar**, **Rechazar** o **Editar** |
| **RF-024** | **Captura manual** de una publicación, con evidencia (CU-012) |
| **RF-025** | **Control de homónimos**: lo rechazado queda como registro de exclusiones (CU-013) |

## Estados de una autoría

`PENDIENTE` → `VALIDADA` o `RECHAZADA`. Un rechazo queda como exclusión y **no se reinicia** en escaneos posteriores (D-122).

## Reglas

| Regla | Decisión |
|---|---|
| La publicación capturada a mano nace **Validada** si la registra el propio docente y **Pendiente** si la registra Administración o Coordinación | D-102 |
| Un Docente ve solo su propia producción | RNF-005 |
| Las exclusiones por homónimo quedan fuera del conteo de validadas | D-122 |

## Pendientes

- **D-202** ¿Solo el docente confirma lo que Administración capturó a su nombre, o también Administración y Coordinación? Hoy ambos pueden.
- Paginación, búsqueda y orden de la bandeja (issue #115); registro manual en modal con selector de profesor (#187); seguimiento visual del #160 (#190).
- **D-211** El conteo de Validación suma autorías, no obras únicas; se acordará un servicio compartido.

Ver también: [Permisos y roles](Permisos-y-roles) · [Guía de usuario por rol](Guia-de-usuario-por-rol#docente).
