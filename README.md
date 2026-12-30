# Odoo References

Ejemplos, laboratorios y ejercicios prácticos siguiendo la documentación oficial de **Odoo Developer** (ORM, vistas, seguridad, OWL, controllers, External API, etc.), organizados por versión en ramas (`18.0`, `19.0`, `20.0`).

## Estructura

- `addons/` — Módulos instalables de Odoo (ORM, vistas, seguridad XML/CSV, OWL, controllers, QWeb, tests `TransactionCase`/`HttpCase`/HOOT).
- `scripts/` — Scripts Python ejecutados con `env` vivo mediante `odoo-bin shell`.
- `rpc/` — Clientes externos contra la API de Odoo (XML-RPC, JSON-RPC, JSON-2 API en `19.0`/`20.0`) y archivos `.http` para probar endpoints/controllers.
- `sql/` — Consultas PostgreSQL de introspección (`EXPLAIN ANALYZE`, `pg_locks`, `ir_model_data`, `ir_rule`, `ir_model_access`, constraints reales de tabla).
- `notes/` — Apuntes breves en Markdown por tema con enlaces a la documentación oficial y diferencias observadas entre `18.0`, `19.0` y `20.0`.

## Ramas

| Rama | Versión de Odoo |
| :--- | :--- |
| `18.0` | Odoo 18.0 |
| `19.0` | Odoo 19.0 |
| `20.0` | Odoo 20.0 |

## Uso genérico con Odoo CLI

```bash
# Instalar o actualizar un módulo de addons/
odoo-bin --addons-path=<odoo-addons>,./addons -d <db> -i <modulo> --stop-after-init
odoo-bin --addons-path=<odoo-addons>,./addons -d <db> -u <modulo> --stop-after-init

# Ejecutar un script con `env` en Odoo shell
odoo-bin shell --addons-path=<odoo-addons>,./addons -d <db> < scripts/<archivo>.py

# Ejecutar una consulta SQL de introspección
psql -d <db> -f sql/<consulta>.sql

# Comparar o portar ejemplos entre ramas de versión
git diff 18.0..19.0
git cherry-pick <commit>
```

