# Preguntas frecuentes

## Uso

**No me aparece un módulo en el menú.** Tu rol no tiene acceso. Ver [Guía de usuario por rol](Guia-de-usuario-por-rol). Si lo necesitas, pídelo a Administración.

**El enlace de invitación dice que ya se usó o caducó.** Cada enlace sirve una vez y dura 1 hora. Pide uno nuevo a quien administra la plataforma. Abrirlo no lo gasta; se gasta al pulsar *Continuar*.

**No puedo eliminar un registro.** Está en uso (por ejemplo, un grado asignado a profesores). El mensaje explica quién lo usa; primero hay que desvincularlo.

**No puedo editar ni borrar un reconocimiento.** Si forma parte del resultado oficial de una convocatoria, se protege (D-107).

**Busco «Alarcon» y no aparece «Alarcón».** La búsqueda aún distingue acentos en nombres propios. Está pendiente de acordar (D-213).

**¿Por qué no hay escaneo automático cada día?** Se retiró: solo Coordinación inicia, reintenta o continúa búsquedas manuales (D-121), para evitar consultas automáticas o lanzadas por otro rol.

**El escaneo se detuvo al cerrar el navegador.** Vuelve a *Producción › Escanear*: la pantalla muestra el trabajo pendiente y se reanuda con **Continuar búsqueda pendiente**, sin reiniciar lo ya hecho.

**¿Por qué una publicación no aparece como nueva si ya la rechacé?** Un escaneo no vuelve a proponer una combinación profesor–publicación ya rechazada (D-122); se muestra aparte como «omitida por rechazo previo».

**¿Por qué Crossref dice «falta identificador»?** Crossref solo se consulta por ORCID (D-125). Sin ORCID no se hace la consulta, para no mezclar homónimos.

## Datos y reglas

**¿Puedo ver datos para probar?** Sí: hay 50 profesores ficticios y datos relacionados, marcados como demostración. Ver [Primeros pasos](Primeros-pasos#datos-de-demostración). Nunca se usan datos reales.

**¿Quién puede ser integrante de un cuerpo académico?** Profesores de tiempo completo con estatus laboral activo; el primero debe tener PRODEP vigente (D-108, D-109).

**¿Dos reconocimientos de la misma persona pueden traslaparse?** No. SNII y PRODEP usan la misma regla de traslape (D-103).

## Equipo de desarrollo

**¿Puedo correr `prisma migrate dev`?** No. Ver [Base de datos compartida](Base-de-datos-compartida).

**¿Por qué mi `Cierra #12` no cerró el issue?** GitHub solo reconoce `Closes`, `Fixes` o `Resolves` (D-004).

**¿Puedo cerrar o reasignar un issue con mi agente de IA?** No: lo decide una persona. Ver [Flujo de trabajo](Flujo-de-trabajo).

**¿Por qué no usamos Python?** Ver [Arquitectura y stack](Arquitectura-y-stack#por-qué-este-stack).

**¿Dónde registro una decisión?** En `docs/DECISIONES.md`, por PR. Ver [Decisiones](Decisiones).
