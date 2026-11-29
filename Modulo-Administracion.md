# Administración (panel)

**Estado: integrado** · no es un módulo del SDD: se creó a petición del equipo en cuatro fases (D-241) · responsable I1 · código en `src/app/administracion/` y `src/modules/administracion/` · acceso: **solo Administrador**.

Es el panel de quien administra la plataforma: usuarios y roles, la bitácora de lo que se hace, la calidad de los datos, el estado del escaneo y del sistema, y las descargas de sus listados. No guarda datos propios del negocio: lee lo que ya existe en los demás módulos y deja constancia de sus cambios.

## Pantallas

| Pantalla | Para qué sirve |
|---|---|
| **Inicio** (`/administracion`) | Tarjetas con profesores activos, cuerpos académicos, vigencias por vencer, pendientes de validación y usuarios con acceso; el panel «Requiere atención» (cada punto lleva a la pantalla donde se corrige) y la actividad reciente |
| **Usuarios y roles** | Quién tiene acceso y qué rol. Se puede cambiar el rol, vincular o desvincular al profesor, desactivar y reactivar, e invitar. Incluye la matriz de «qué puede hacer cada rol», tomada del registro de módulos |
| **Auditoría** | La bitácora de solo lectura: quién hizo qué y cuándo. Búsqueda libre, filtros por módulo, acción y periodo, y rango libre «Desde» y «Hasta» |
| **Calidad de datos** | Inconsistencias que el administrador puede corregir; cada hallazgo enlaza a donde se arregla |
| **Control del escaneo** | Resumen de solo lectura de las búsquedas de publicaciones, con cancelar y reintentar |
| **Estado del sistema** | Si la base responde, si hay clave de Scopus y protección de claves, el entorno y la versión desplegada |

Los catálogos de **áreas y subáreas** no están en el panel: viven en [Catálogos](Modulo-Catalogos-y-Profesores).

## Usuarios, roles e invitaciones

- **Reglas:** siempre debe quedar al menos un administrador activo; nadie puede desactivar su propio acceso; un profesor tiene un solo perfil. Desactivar conserva los registros de la persona.
- **Invitar usuario (D-301):** el panel **no crea cuentas**. Guarda una *invitación pendiente* (correo, rol y profesor opcional) y deja constancia en la bitácora. Una persona del equipo ejecuta `npm run invitar:pendientes`, que crea el acceso en Supabase Auth, vincula al profesor, imprime el enlace (sin enviar correo) y borra la invitación. La clave `SUPABASE_SECRET_KEY` solo se usa en `scripts/`, nunca en la aplicación.
- Una cuenta desactivada no entra a ningún módulo.

## Bitácora de auditoría

La tabla `Auditoria` guarda la persona, el módulo, la acción, el registro afectado y un resumen legible. **Es un registro histórico: no se edita ni se elimina.**

| Módulo | Qué se registra |
|---|---|
| Administración | Cambiar rol o profesor, desactivar y reactivar un usuario, invitar o cancelar una invitación, exportar un listado |
| Catálogos | Eliminar grados, divisiones, departamentos, áreas y subáreas |
| Profesores | Eliminar un profesor |
| SNII y PRODEP | Eliminar un reconocimiento |
| Cuerpos académicos | Eliminar un cuerpo, una LGAC o un integrante |
| Convocatorias | Confirmar una carga, eliminar una carga o un participante |
| Validación | Dictaminar una publicación (confirmar autoría o rechazar un homónimo) y eliminar una manual |

**Cómo se registra (D-294):** la función compartida `registrarAuditoria` (`src/lib/auditoria.ts`) se llama dentro de la misma transacción que el cambio, así que *el cambio y su constancia se guardan juntos o no se guarda ninguno*. El resumen lleva **identificadores y conteos, nunca nombres de profesores**; el de usuarios conserva el correo de la persona afectada porque es su dato de acceso. Las acciones y los textos viven en `src/modules/administracion/auditoria.ts`.

```ts
await prisma.$transaction([
  prisma.perfil.update({ /* el cambio */ }),
  registrarAuditoria(prisma, eventoAuditoria("usuario.editado", actor, { tipo: "Perfil", id }, resumen)),
]);
```

## Calidad de datos

Seis reglas, calculadas al abrir la página (no se guardan):

| Regla | Qué detecta |
|---|---|
| Cuerpo académico sin líder | Un CA sin líder asignado |
| Líder que no es integrante | El líder de un CA no figura entre sus integrantes |
| Integrante de baja o trasladado | Sin casos por ahora: se quitaron esos estatus (D-273); la regla queda lista por si vuelven |
| Sin ORCID ni Scopus | No se pueden buscar sus publicaciones |
| Sin perfil de acceso | Profesor activo sin cuenta; **no se lista por omisión** (D-299), solo con su filtro y como cifra en el inicio |
| Vigencia vencida | SNII, PRODEP o CA que el semáforo de [Reportes](Modulo-Reportes) pinta de rojo; solo cuenta el último periodo de cada persona |

Los hallazgos se filtran, ordenan y paginan **en memoria**: es una excepción a [D-009](Listados-busqueda-orden-y-paginacion) acordada en D-300, porque la lista se calcula y no existe como tabla.

## Exportaciones

Los listados de Usuarios, Auditoría y Calidad se descargan en **Excel** y **PDF** con los mismos filtros de la pantalla.

- Excel admite hasta **10,000 filas** y PDF hasta **2,000**; si se pasa, el mensaje pide acotar con filtros.
- Los textos que empiezan con `=`, `+` o `@` se guardan como texto en Excel, nunca como fórmula.
- Cada descarga queda registrada en la bitácora con los filtros usados.

## Qué falta

El detalle y los responsables están en [Pendientes y próximo semestre](Pendientes-y-proximo-semestre). En corto: la revisión visual con sesión real (#282), las reglas de calidad que dependen de Validación (#278), el control del escaneo completo (#279) y los parámetros globales (#280).

Ver también: [Permisos y roles](Permisos-y-roles) · [Operación y despliegue](Operacion-y-despliegue) · [Decisiones](Decisiones).
