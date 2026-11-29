# Importación de datos reales: el procedimiento

La base de desarrollo compartida admite datos reales de profesores **solo por este flujo** (D-259). Esta página resume *cómo* se hace. **No contiene datos, nombres ni conteos de personas**: el repositorio y la wiki son públicos. El detalle vive en [`docs/IMPORTACION_DATOS_REALES.md`](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/docs/IMPORTACION_DATOS_REALES.md) y el plan por fases en [`docs/PLAN_IMPORTACION_DATOS_REALES_2027.md`](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/docs/PLAN_IMPORTACION_DATOS_REALES_2027.md).

## Reglas que no se rompen

1. **Se importa solo lo que no es ambiguo.** Lo dudoso se excluye y se anota para revisarlo con el cliente. No se adivina ni se corrige a mano en la base.
2. **La exclusión es por campo cuando se puede.** Un identificador dudoso queda vacío y la persona se importa; solo se excluye a la persona cuando no se puede identificar sin adivinar.
3. **Lo obligatorio que el cliente no entregó se guarda como pendiente marcado**, nunca inventado (D-260): el código y el correo llevan un prefijo y un dominio reservados, y género y tipo de contratación valen `PENDIENTE`. Nunca se infiere el género por el nombre.
4. **Todo lo cargado es identificable y reversible**, igual que los datos de demostración.
5. **Los archivos reales viven solo en `datos-reales/`**, una carpeta que git ignora. Nunca van al repositorio, a issues, a PR, a capturas ni a esta wiki.

## Cómo se hace una carga

Cada fase sigue el mismo ciclo, con su issue y su revisión:

1. **Validar:** `npm run importar:validar` lee los archivos de `datos-reales/` sin tocar la base. Se niega a correr si la carpeta no está ignorada por git y solo imprime conteos.
2. **Simular:** el comando `…:simular` de la fase muestra qué haría, sin escribir.
3. **Aplicar:** el comando `…:aplicar -- --confirmo` escribe en la base compartida. Lo ejecuta una persona del equipo, no un agente.
4. **Verificar:** contar y repetir la simulación (que dé cero por crear).
5. **Revertir** si hace falta: el comando `…:revertir` o `…:limpiar` quita solo lo que la importación marcó y nadie ha tocado.

Las fases por módulo (profesores, altas, SNII, PRODEP, cuerpos académicos) tienen sus propios comandos `importar:*` en `package.json`.

## Después de importar

- Cada dato pendiente se corrige desde la pantalla del módulo con *Editar*, nunca con SQL.
- Quien tiene la contratación pendiente no cuenta como tiempo completo en PRODEP, Cuerpos Académicos ni en las cifras de tiempo completo de los reportes, hasta completar su registro.
- Quien tenga código anterior a un cambio de esquema debe hacer `git pull` y `npx prisma generate`: la base compartida también la usa el sitio publicado.
- Los datos de demostración se limpian al final, con una decisión registrada (`npm run db:demo:limpiar`).

## Lo que nunca se hace

- Copiar datos reales a pruebas, semillas, capturas, issues, PR, commits o a esta wiki.
- Cargar datos a mano en la base compartida.
- Reiniciar o borrar la base para empezar de nuevo (ver [Base de datos compartida](Base-de-datos-compartida)).

Ver también: [Base de datos compartida](Base-de-datos-compartida) · [Decisiones](Decisiones) · [Primeros pasos](Primeros-pasos).
