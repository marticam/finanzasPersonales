# Notas para Claude

- Idioma: todo en español (UI, commits, PRs).
- La app es un solo archivo: `app/index.html`. Sin build ni dependencias; JS plano dentro de `{ }` al final del body.
- Se publica como artifact de Claude con slug `ec67fdf6-01d2-4f6f-87a4-c9bfd0ffc748`. Al cambiar la app, actualiza el artifact desde este archivo (publish_files con `as: index.html`). Capacidades declaradas: `db` y `user`.

## Modelo de datos

Cada usuario guarda en `data/users/<id>/` (privado):

- `lists/cuentas/<id>`: `{nombre, tipo, saldo, mon, fs, ts, apartado}`. `fs` = fecha del saldo; solo cuentan movimientos posteriores. `apartado: 'si'` o tipo `Propiedad` la excluyen del dinero libre.
- `lists/deudas/<id>`: `{nombre, tipo, saldo, mon, fs, ts, tasa, min, dia, contado}`. `contado: 'si'` = tarjeta que se paga completa; no entra al plan de deudas.
- `lists/metas/<id>`: `{nombre, objetivo, inicial, limite, cta}`. Con `cta`, el avance es el saldo de esa cuenta y no se suma otra vez al haber.
- `lists/movs/<id>`: `{tipo: ingreso|gasto|pago|ahorro, monto, mon, fecha, cat, cuenta, deuda, meta, nota, ts}`. `cuenta: 'd:<id de deuda>'` = gasto hecho con esa tarjeta.
- `lists/plan/<id>`: `{nombre, tipo: ingreso|gasto, frec: mes|unico, monto, mon, dia, desde, hasta, fecha, hecho, deuda}`. Alimenta la proyección.
- `lists/cortes/<id>`: `{fecha, monto, cats}`. Cortes de tarjeta en moneda principal, sin tasa cero; `cats` es `{categoría: monto}`.
- `ajustes`: `{moneda, mon2, tc, colchon, tope, corte, extra, planDesde, metodo: ava|bola}`. `tc` = unidades de `mon2` por 1 de `moneda`.

Un ítem sin `mon` usa la moneda principal. No guardar datos financieros reales en el repositorio.

Los ítems de ejemplo llevan `demo: true`. No cambiar nombres de claves ni ids sin migrar los datos guardados.
