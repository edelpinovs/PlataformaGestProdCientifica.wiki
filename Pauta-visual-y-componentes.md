# Pauta visual y componentes

Fuente de verdad: [`docs/diseno/PAUTA_VISUAL.md`](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/docs/diseno/PAUTA_VISUAL.md). Léela antes de crear o cambiar una pantalla. La prueba `src/components/pauta-visual.test.ts` la hace cumplir en el CI: **si falla, corrige el código; no la desactives ni la edites para que pase.**

## Estructura

- Toda página con sesión va dentro de **`<Marco>`** (`@/components/marco`: menú lateral, título y usuario), con `activo` igual al slug del módulo. Subpáginas con `volver={{ href, texto }}`.
- Las pantallas sin sesión usan **`<PantallaAcceso>`**.
- **No pongas otro `<h1>`** ni otro menú: el título lo da `Marco`.

## Piezas (`@/components/ui`)

`Panel`, `EstadoVacio`, `Aviso`, `EtiquetaEstado`, `Icono`, `claseBoton`, `claseCampo(conError)`, `claseEtiqueta`, `claseTabla`. Úsalas antes de escribir clases. Si falta una pieza que se repetirá, agrégala ahí (es un cambio en `src/components/`: avísalo).

Otras piezas compartidas:

| Pieza | Para qué |
|---|---|
| `<FilaEditable>` (`fila-editable`) | Fila de listado con *Editar* y *Eliminar* |
| `<BarraListado>`, `<EncabezadoOrdenable>`, `<PaginacionListado>` (`listado`) | Búsqueda, orden y paginación |
| `ModalAlta` (`modal-alta`) | Alta en modal con foco, Escape y «Guardando…» (D-214); la usa el registro de profesores (piloto, D-216) y los demás módulos se migran por issue |
| `SelectorProfesor` | Selector con búsqueda y teclado; el servidor revalida (D-215); ya se usa en Producción (Escanear y Publicaciones, D-220) |
| Selector de tema | Botón *Tema oscuro* / *Tema claro* |

## Colores

**Solo por nombre**, definidos en `src/app/globals.css`: `bg-fondo`, `bg-superficie`, `bg-superficie-alt`, `bg-marca`, `text-sobre-marca`, `bg-marca-suave`, `bg-marca-tenue`, `hover:bg-hover`, `border-linea`, `text-texto`, `text-texto-2`, `text-texto-3`, `text-exito` / `bg-exito-suave`, `text-aviso` / `bg-aviso-suave`, `text-peligro` / `bg-peligro-suave`. En `style`, `var(--marca)`.

**Prohibido en `.tsx`:** hexadecimales, `rgb()` / `hsl()`, colores de la paleta de Tailwind (`teal-700`, `text-white`…) y colores con `dark:`. Un color nuevo se agrega en `globals.css` con versión clara y oscura y **contraste AA (4.5:1)** en ambas.

## Tema oscuro

Lo elige cada persona desde el menú (cookie `tema`, un año). **No sigue el tema del sistema operativo** y no se escriben variantes oscuras a mano: los colores con nombre cambian solos.

## Forma y texto

- Paneles `rounded-2xl` sin borde ni sombra; botones, campos y enlaces del menú `rounded-xl`; etiquetas de estado `rounded-full`.
- Separación `gap-4` dentro de una sección y `gap-5` entre secciones (la da `Marco`).
- Títulos de panel `text-base font-semibold`; notas y subtítulos `text-xs` o `text-sm` en `text-texto-3`. Mensajes en español, cortos y sin culpar a la persona.
- Tipografía Geist.

## Accesibilidad

Cada campo dentro de su `<label>`; `aria-invalid` en el campo con error; errores con `<Aviso tipo="error">` (anuncia con `role="alert"`); iconos decorativos con `aria-hidden`.

## Marca

El nombre visible es **SIGeC** (D-217) y los archivos de marca están en `docs/diseno/marca/`. Conservan sus colores originales: es una excepción limitada a esos archivos, que no se copian a `.tsx` ni a `globals.css`, y los logos no cargan fuentes remotas.

## Antes de entregar una pantalla

Revísala en el navegador en **tema claro, tema oscuro y vista de celular** (las columnas se apilan, sin desplazamiento horizontal). Si no pudiste verla, dilo en el PR.
