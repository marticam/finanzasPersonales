# Historial de la conversación con Claude (19 dic 2026)

Resumen de la conversación en el proyecto "finanzasPersonales" de claude.ai, para que Claude en VS Code tenga el contexto.

## Lo que pidió Camilo

> Quiero desarrollar una aplicación para poder ordenar mis gastos, ver cuánto tengo en el haber, cuánto tengo en el deber, pagos, entradas de salarios. Quiero setear objetivos de ahorro, y quiero salir de deudas pronto.

## Lo que se hizo

1. Se creó la app **Mis finanzas** como artifact de Claude: https://claude.ai/artifact/WCAPsL3aHj8A2VgBbSpBWf
   - Franja superior con patrimonio neto (haber − deber), barras de haber y deber, y fecha estimada sin deudas.
   - Resumen mensual: ingresos, gastos, pagos a deudas, ahorro y lo que queda; gastos por categoría; próximos pagos; botones rápidos (+ Salario, + Gasto, + Pago, + Aporte).
   - Deudas con saldo, tasa, mínimo, día de pago y plan para salir de deudas: avalancha vs bola de nieve vs solo mínimos, con monto extra mensual.
   - Metas de ahorro con avance y aporte mensual sugerido.
   - Movimientos con filtros, edición, eliminación y deshacer.
   - Datos de ejemplo que se cargan y se quitan con un botón (marcados `demo: true`).
   - Moneda detectada por el idioma del navegador; se cambia en Cuentas.
   - Datos guardados en la base privada de la cuenta de cada usuario (capacidades `db` y `user`). Fuera de Claude usa `localStorage`.
2. Se subió el código a GitHub en la rama `app-inicial` (PR #1) con `README.md` y `CLAUDE.md`.

3. Segunda sesión, en VS Code (19 dic 2026):
   - Pestaña **Plan** con pagos e ingresos mensuales y fechas únicas, que alimentan una proyección a 12 meses.
   - El Resumen abre con una tabla paso a paso: qué entra, qué sale, cuánto queda y cuál es el punto más bajo.
   - Segunda moneda con tipo de cambio, tarjetas de contado con tope por corte, colchón y cuentas apartadas.
   - Curva de deudas en el tiempo y mes de inicio de los abonos extra.

## Decisiones y temas abiertos

- **Compartir con la esposa**: hoy cada persona guarda sus datos por separado; si comparten el artifact, ella ve su app vacía. Pendiente decidir si se cambia a finanzas del hogar compartidas (ambos ven y editan lo mismo). Eso implica mover los datos de `data/users/<id>/` a una ruta compartida con reglas de acceso, y migrar lo ya guardado.
- **Skills**: Camilo quiere crear skills (por ejemplo, registrar gastos en lenguaje natural) y trabajar la app de forma colaborativa.
- **Actualizar el artifact**: un push a GitHub no actualiza el link de la app. Hay que volver a publicar `app/index.html` en el artifact (slug `ec67fdf6-01d2-4f6f-87a4-c9bfd0ffc748`) con las herramientas de artifacts de Claude.

## Ideas sugeridas para seguir

- Finanzas compartidas del hogar.
- Presupuesto por categoría con alerta al pasarse.
- Skill para registrar gastos escribiendo en lenguaje natural.
