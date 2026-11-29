# Listados: búsqueda, orden y paginación

Todo listado de registros del sistema se comporta igual (**D-009**). La regla completa vive en [`AGENTS.md`](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/AGENTS.md) y en la [pauta visual](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/docs/diseno/PAUTA_VISUAL.md); esta página es el resumen para quien usa el sistema y para quien programa una pantalla nueva.

## Para quien usa el sistema

| Qué | Cómo funciona |
|---|---|
| **Paginación** | De 10 en 10. Debajo de la tabla: «Mostrando a–b de N», *Anterior* y *Siguiente* |
| **Búsqueda** | Un cuadro de texto libre que busca en cualquier dato que muestra la lista, sin distinguir mayúsculas ni acentos |
| **Orden** | Haz clic en un encabezado: alfabético para texto, numérico o cronológico según el tipo. Otro clic invierte el sentido. En celular, donde las columnas se apilan, hay un selector «Ordenar por» |
| **Filtros** | Para las columnas de valores finitos (estado, tipo, división…) |
| **Enlace compartible** | La búsqueda, los filtros, el orden y la página van en la dirección: copiar la URL comparte la vista |

Al cambiar la búsqueda, un filtro o el orden, la lista vuelve a la página 1. Una página fuera de rango muestra la última.

## Para quien programa una pantalla

1. **El estado vive en la URL** (`pagina`, `q`, `orden`, `dir` y cada filtro) y se valida **en el servidor** con Zod. El nombre de la columna solo se acepta si está en una lista permitida; nunca va directo a `orderBy`.
2. **La consulta usa `skip` y `take`** con `count` y un desempate por `id`, para que el orden sea estable.
3. **La búsqueda escapa `%`, `_` y `\`.**
4. **Piezas compartidas:**
   - `src/lib/listados/consulta.ts`: `analizarListado`, `paginar`, `ordenarPor`, `condicionTexto` y `escaparBusqueda`.
   - `@/components/listado`: `<BarraListado>`, `<EncabezadoOrdenable>` y `<PaginacionListado>`.
5. **Cada módulo declara sus columnas y campos de búsqueda** en `src/modules/<módulo>/<nombre>-listado.ts`, con su prueba. El ejemplo de referencia es Grados científicos (`src/app/catalogos/grados/`).
6. **Editar y Eliminar** en cada fila (`<FilaEditable>`) para los roles que dan de alta ese registro, con la misma protección en la página y en cada Server Action. Eliminar pide confirmación y no borra un registro en uso: explica por qué (#59).

## Piezas relacionadas

| Pieza | Decisión | Qué hace |
|---|---|---|
| `<ModalAlta>` | D-214 | El alta de un registro se abre en un modal que no se cierra hasta confirmar el guardado y no permite envíos repetidos |
| Selector de profesor | D-215 | Elegir un profesor con búsqueda por nombre, apellidos y código; el servidor vuelve a validar la elección |
| `<ModalDetalle>` | D-277 | Detalle de solo lectura de un registro, con el parámetro `ver` de la URL que conserva la vista de la lista. Piloto en Profesores |

## Excepciones

Un listado puede no seguir la regla si se justifica en su issue. Hoy:

- **Calidad de datos** se filtra, ordena y pagina en memoria porque los hallazgos se calculan al abrir la página y no existen como tabla (D-300). Ver [Administración](Modulo-Administracion).
- **Bitácora de auditoría:** no tiene *Editar* ni *Eliminar*, porque es un registro histórico (excepción a #59).

## Pendiente de decidir

- **Sugerencias o autocompletado** en el cuadro de búsqueda (D-308, #458): afectaría a todos los listados, así que no se implementa hasta decidirlo. Ver [Pendientes y próximo semestre](Pendientes-y-proximo-semestre).

Ver también: [Pauta visual y componentes](Pauta-visual-y-componentes) · [Flujo de trabajo](Flujo-de-trabajo) · [Decisiones](Decisiones).
