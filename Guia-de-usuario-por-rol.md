# Guía de usuario por rol

La plataforma tiene tres roles (RNF-005). El menú lateral muestra solo los módulos a los que tu rol tiene acceso, y el servidor lo vuelve a comprobar en cada página y cada acción: ocultar un botón no es seguridad. Detalle técnico en [Permisos y roles](Permisos-y-roles).

## Quién ve qué

| Módulo | Administrador | Coordinación de Investigación | Docente |
|---|:-:|:-:|:-:|
| Inicio (panel de resumen) | ✓ | ✓ | ✓ |
| [Catálogos](Modulo-Catalogos-y-Profesores) | ✓ | | |
| [Profesores](Modulo-Catalogos-y-Profesores) | ✓ | ✓ | |
| [Reconocimientos SNII y PRODEP](Modulo-Reconocimientos) | ✓ | ✓ | |
| [Cuerpos académicos](Modulo-Cuerpos-Academicos) | ✓ | ✓ | |
| [Convocatorias](Modulo-Convocatorias) | ✓ | ✓ | |
| [Motor de escaneo](Modulo-Motor-de-escaneo) | ✓ (consulta y configuración de Scopus) | ✓ (inicia búsquedas) | |
| [Validación de producción](Modulo-Validacion) | ✓ | ✓ | ✓ |
| [Reportes](Modulo-Reportes) | ✓ | ✓ | |
| Cambiar contraseña | ✓ | ✓ | ✓ |

## Primer acceso

1. Recibes un enlace de invitación de quien administra la plataforma. Sirve **una sola vez** y caduca en 1 hora; si caduca, pide otro.
2. Ábrelo, pulsa **Continuar** y define tu contraseña.
3. Con ese correo y contraseña entras al sitio. Puedes cambiarla en *Cambiar contraseña*.

> El inicio de sesión con SIIAU está preparado pero **no activado** (D-207).

## Administrador

Da de alta y mantiene los **catálogos** (grados científicos, divisiones, departamentos, programas educativos), y puede hacer todo lo que hace Coordinación. Además es la única persona que puede **configurar la clave institucional de Scopus** (se guarda cifrada) desde Producción.

## Coordinación de Investigación

Es el rol de trabajo diario:

- Registra y mantiene **profesores**, sus **reconocimientos SNII y PRODEP**, **cuerpos académicos** (integrantes, líder y LGAC) y las **cargas de resultados** de convocatorias.
- **Inicia, reintenta y continúa las búsquedas de producción** en el motor de escaneo (D-121). Las búsquedas son manuales: no hay escaneo automático diario.
- Revisa y valida la producción detectada, y consulta los reportes.

## Docente

Ve la **bandeja de validación de su propia producción**: confirma, rechaza o corrige las publicaciones que el sistema le atribuye, y puede **registrar publicaciones manualmente**. Lo que registra el propio docente nace *validado*; lo que registra Administración o Coordinación a su nombre nace *pendiente* (D-102). Un Docente no ve datos de otros profesores.

## Cosas comunes a todos los listados

- **10 registros por página**, con «Mostrando a–b de N» y Anterior / Siguiente.
- **Cuadro de búsqueda** de texto libre sobre los campos visibles (ignora mayúsculas; los acentos todavía cuentan, D-213).
- **Orden** al pulsar el encabezado de cada columna, y **filtros** en las columnas de valores finitos (estado, tipo, división…). En celular hay un selector «Ordenar por».
- La búsqueda, el orden y la página quedan en la dirección: puedes copiar el enlace.
- **Editar y Eliminar** en cada fila, solo para quien puede dar de alta ese registro. Eliminar pide confirmación y **no borra un registro que está en uso**: explica por qué.
- **Tema claro u oscuro** desde el botón del menú; se recuerda un año.
