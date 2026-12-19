# Notas para Claude

- Idioma: todo en español (UI, commits, PRs).
- La app es un solo archivo: `app/index.html`. Sin build ni dependencias; JS plano dentro de `{ }` al final del body.
- Se publica como artifact de Claude con slug `ec67fdf6-01d2-4f6f-87a4-c9bfd0ffc748`. Al cambiar la app, actualiza el artifact desde este archivo (publish_files con `as: index.html`). Capacidades declaradas: `db` y `user`.

## Modelo de datos

Cada usuario guarda en `data/users/<id>/` (privado):

- `lists/cuentas/<id>`: `{nombre, tipo, saldo, fs, ts}`. `fs` = fecha del saldo; solo cuentan movimientos posteriores.
- `lists/deudas/<id>`: `{nombre, tipo, saldo, fs, ts, tasa, min, dia}`.
- `lists/metas/<id>`: `{nombre, objetivo, inicial, limite}`.
- `lists/movs/<id>`: `{tipo: ingreso|gasto|pago|ahorro, monto, fecha, cat, cuenta, deuda, meta, nota, ts}`.
- `ajustes`: `{moneda, extra, metodo: ava|bola}`.

Los ítems de ejemplo llevan `demo: true`. No cambiar nombres de claves ni ids sin migrar los datos guardados.
