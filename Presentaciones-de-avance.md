# Presentaciones de avance

Entregas del Equipo #1 en la Maestría en Ingeniería de Software (CUValles, UdeG). Los archivos de entrega se guardan en [`docs/entregas/`](https://github.com/edelpinovs/PlataformaGestProdCientifica/tree/main/docs/entregas) cuando el equipo decide publicarlos.

| # | Entrega | Contenido | Archivo |
|---|---|---|---|
| 2.ª | **Segunda presentación de avances: plan de pruebas** | Automatización de pruebas: qué es, beneficios, qué automatizar y cuándo no, tipos de pruebas, herramientas y 10 casos de prueba aplicados a la PGPC (AT-01 a AT-10) | [`Segunda_presentacion_avances_plan_de_pruebas.pdf`](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/docs/entregas/Segunda_presentacion_avances_plan_de_pruebas.pdf) |
| 3.ª | **Tercera presentación de avances** | Estado del proyecto: resumen ejecutivo, avance por módulo, lo que ya hace la plataforma, calidad del proceso, pruebas, riesgos y ruta hasta la integración | [PDF](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/docs/entregas/Tercera_presentacion_avances.pdf) · [PPTX](https://github.com/edelpinovs/PlataformaGestProdCientifica/blob/main/docs/entregas/Tercera_presentacion_avances.pptx) |

## Resumen de la tercera presentación (corte del 8 de noviembre)

- **18 de 30 RF** con su issue cerrado (60 %) frente a ≈ 66 % del tiempo transcurrido.
- Completos: Catálogos, Profesores, Cuerpos académicos, Motor de escaneo y Validación. Atrasados: **PRODEP** (RF-008 a 011) e **ingesta de convocatorias** (RF-017 a 019). **Reportes** sin iniciar.
- Del plan de pruebas de la segunda presentación: la base (reglas con Vitest y CI en cada PR) está construida; faltan las pruebas E2E con Playwright, de carga con k6 y de humo con Newman. Ver [Pruebas y CI](Pruebas-y-CI).
- Ruta: sprint 4 (10–23 nov), sprint 5 (24–30 nov, congelamiento) y sprint 6 (1–9 dic). Ver [Plan y cronograma](Plan-y-cronograma).

Las cifras de esta wiki se actualizan en [Estado y seguimiento](Estado-y-seguimiento).
