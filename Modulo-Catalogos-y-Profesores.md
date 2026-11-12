# Catálogos y Profesores (M1 y M2)

**Estado: completo** · M1 RF-001 a 003 (3/3) · M2 RF-004 a 006 (3/3) · liberados el 5 de octubre · responsables I1 (M1) e I2 (M2) · código en `src/app/catalogos/`, `src/app/profesores/`, `src/modules/catalogos/` y `src/modules/profesores/`.

## Catálogos (M1) · solo Administrador

| Catálogo | Reglas |
|---|---|
| **Grados científicos** (RF-001) | Nombre y nomenclatura no se duplican. Editar y eliminar; no se borra un grado asignado a un profesor |
| **Divisiones** (RF-002) | Sin duplicados. No se borra una división con departamentos |
| **Departamentos** (RF-003) | Pertenecen a una división; sin duplicados. No se borra uno con profesores, programas o cuerpos académicos |
| **Programas educativos** | Existen en el modelo y se vinculan con departamentos y profesores; el SDD no los traía y se agregaron (plan, §8 punto 2) |

Los tres listados siguen la regla común de paginación, búsqueda y orden (D-009). Los catálogos fueron el piloto de la pieza compartida de listados (D-114).

## Directorio de profesores (M2) · Administrador y Coordinación

Perfil, adscripción, contratación, estatus laboral e identificadores. **El rol Coordinación puede registrar, editar y eliminar profesores igual que Administrador** (D-117), con la misma protección en la página y en cada acción.

| Requisito | Qué hace |
|---|---|
| **RF-004** Registro | Código CUValles, nombres, apellidos, correo, género, grado, departamento y programas |
| **RF-005** Unicidad de identificadores | Código, correo, CVU, ORCID, Scopus ID y Scholar ID no se repiten; lo respalda la base con `@unique` y el servicio da un mensaje claro |
| **RF-006** Contratación y estatus | Tipo de contratación (tiempo completo, asignatura…) y estatus laboral (Activo, Licencia, Baja temporal, Baja posdoctoral o Trasladado) |

Reglas que conviene conocer:

- El nombre se guarda también **normalizado** (sin acentos, en minúsculas) para el cruce con listados oficiales (RF-018).
- Los formularios **no aceptan dígitos en los nombres**: un profesor demo como «Nombre 01» no pasa la validación hasta que se le cambia el nombre.
- No se borra un profesor con reconocimientos, autorías, participaciones o pertenencia a cuerpos académicos.
- El listado busca por palabras en nombre, apellidos, código, contratación y estatus.
- **Registrar profesor** se abre en un **modal** (`ModalAlta`): es el **piloto** de las piezas compartidas (D-214, D-216) y quedó integrado sin revisión de otra persona, así que sigue pendiente la revisión del dueño del módulo.

## Pendiente

- Búsqueda tolerante a acentos (D-213).
- Migración del alta de catálogos a modal (issue #184).

Ver también: [Modelo de datos](Modelo-de-datos) · [Permisos y roles](Permisos-y-roles).
