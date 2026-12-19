# finanzasPersonales

App web para ordenar las finanzas personales: gastos, ingresos (salarios), haber y deber, pagos de deudas, metas de ahorro y un plan para salir de deudas.

Versión en uso: [Mis finanzas](https://claude.ai/artifact/WCAPsL3aHj8A2VgBbSpBWf) (artifact de Claude).

## Qué hace

- **Paso a paso**: tabla con lo que entra, lo que sale y cuánto queda después de cada pago grande.
- **Proyección**: gráfico del dinero libre a 12 meses según los pagos e ingresos de la pestaña Plan.
- **Dos monedas**: cada cuenta, deuda y movimiento puede ir en la principal o en la segunda, con tipo de cambio.
- **Tarjetas**: gasto por corte contra un tope, con aviso al acercarse.
- **Patrimonio neto**: haber (cuentas + ahorro en metas) menos deber (saldo de deudas).
- **Resumen mensual**: ingresos, gastos, pagos a deudas, ahorro y lo que queda; gastos por categoría y próximos pagos.
- **Deudas**: saldo, tasa anual, pago mínimo y día de pago. Cada pago registrado baja el saldo.
- **Plan de deudas**: simula avalancha (tasa más alta primero) y bola de nieve (saldo más chico primero) contra pagar solo mínimos, con un monto extra mensual.
- **Metas de ahorro**: avance y aporte mensual sugerido según la fecha límite.
- **Movimientos**: lista con filtros por mes, tipo y búsqueda; editar, eliminar y deshacer.

## Estructura

```
app/index.html   La app completa (HTML + CSS + JS, sin build)
CLAUDE.md        Notas para trabajar el proyecto con Claude
```

## Desarrollo local

Abre `app/index.html` en el navegador. Fuera de Claude la app guarda en `localStorage` del navegador; dentro del artifact guarda en la base de datos privada de tu cuenta.
