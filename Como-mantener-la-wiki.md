# Cómo mantener la wiki

La wiki de GitHub es un repositorio aparte (`PlataformaGestProdCientifica.wiki.git`). **No pasa por pull request, ni por revisión, ni por el CI**: quien tenga permiso de escritura edita directamente. Por eso se acordó este reparto.

## Qué va dónde

| Contenido | Dónde se escribe | En la wiki |
|---|---|---|
| Decisiones y pendientes de acordar | [`docs/DECISIONES.md`](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/docs/DECISIONES.md) (por PR) | Resumen por tema y enlace |
| Estado de cada PR revisado | [`docs/SEGUIMIENTO.md`](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/docs/SEGUIMIENTO.md) (por PR) | Resumen y enlace |
| Reglas para agentes y equipo | [`AGENTS.md`](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/AGENTS.md) (por PR) | Resumen en [Flujo de trabajo](Flujo-de-trabajo) |
| Registros de prueba por PR | `docs/pruebas/` (por PR) | Solo enlaces, nunca copias |
| Guías de usuario, arquitectura, glosario, preguntas frecuentes | Aquí, en la wiki | — |

**Regla de oro:** si es una decisión del equipo o el estado de una revisión, **se escribe primero en `docs/`** y la wiki lo enlaza. La wiki nunca es la única copia de un acuerdo.

## Qué no se publica

- Valores de `.env`, claves, tokens o enlaces de invitación (solo se nombran las variables).
- Datos reales de profesores. Solo datos ficticios.
- Nombres o datos personales: solo usuarios de GitHub y roles (I1 a I8).
- Copias completas de los registros de `docs/pruebas/`.

## Cómo editar

1. Edita en el navegador (*Wiki › Edit*) o clona `https://github.com/edelpinovs/PlataformaGestProdCientifica.wiki.git`.
2. Nombres de archivo con guiones y sin acentos (`Modulo-Validacion.md`); el título visible lleva acentos.
3. Enlaces entre páginas con `[Texto](Nombre-del-archivo)` sin la extensión `.md`.
4. Las páginas con cifras llevan su fecha de corte. Las cifras se actualizan con `npm run wiki:cifras` (marcas `<!-- cifra:… -->`); no las edites a mano.
5. Si cambias una decisión de cómo se usa la wiki, regístralo en `docs/DECISIONES.md`.

## Cifras con un solo comando

Las cifras de las páginas (RF, issues, PR, pruebas, modelos, decisiones, fechas) llevan una marca que el script reemplaza:

```
<!-- cifra:prIntegrados -->339<!-- /cifra -->
```

Desde el repositorio, con un clon de la wiki al lado:

```bash
git clone https://github.com/edelpinovs/PlataformaGestProdCientifica.wiki.git ../PlataformaGestProdCientifica.wiki
npm run wiki:cifras                    # cuenta (incluye correr las pruebas) y escribe en la wiki
npm run wiki:cifras -- --solo-mostrar  # solo imprime las cifras
git -C ../PlataformaGestProdCientifica.wiki diff   # revisa antes de subir
```

El script **no hace commit ni push**: la wiki es pública y no pasa por revisión, así que la subes tú después de mirar el diff. Necesita la CLI `gh` con sesión. Claves disponibles: `fecha`, `semana`, `totalSemanas`, `diasIntegracion`, `rfCerrados`, `rfTotal`, `issuesCerrados`, `issuesAbiertos`, `issuesTotal`, `prIntegrados`, `pruebas`, `pruebasVerdes`, `archivosConPruebas`, `estadoPruebas`, `archivosPrueba`, `registrosPrueba`, `modelos`, `decisiones`, `ultimaDecision`, `decisionesVigentes` y `decisionesPendientes`.

## Qué se actualiza y cuándo

| Página | Cuándo |
|---|---|
| [Home](Home) y [Estado y seguimiento](Estado-y-seguimiento) | Al cerrar una liberación o cada semana, con la reunión del lunes |
| [Decisiones](Decisiones) | Cuando entra una decisión nueva a `DECISIONES.md` |
| [Modelo de datos](Modelo-de-datos) | Cuando cambia `prisma/schema.prisma` |
| Páginas de módulo y [Administración](Modulo-Administracion) | Cuando un RF del módulo o una pantalla del panel se cierra |
| [Pendientes y próximo semestre](Pendientes-y-proximo-semestre) | Al cerrar un hito o cuando cambia un bloqueo |
| [Listados](Listados-busqueda-orden-y-paginacion) | Cuando cambia la regla D-009 o alguna de sus piezas |
| [Presentaciones de avance](Presentaciones-de-avance) | Después de cada entrega |
