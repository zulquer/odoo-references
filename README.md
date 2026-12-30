# Odoo References

Ejemplos, laboratorios y ejercicios prácticos siguiendo la documentación oficial de **Odoo Developer** (ORM, vistas, seguridad, OWL, controllers, External API, etc.), organizados por versión en ramas (`18.0`, `19.0`, `20.0`).

## Estructura

- `addons/` — Módulos instalables de Odoo (ORM, vistas, seguridad XML/CSV, OWL, controllers, QWeb, tests `TransactionCase`/`HttpCase`/HOOT). Montado en `addons_path` como `/workspace/custom/addons`.
- `scripts/` — Scripts Python internos ejecutados con `env` vivo vía `odoo shell` o `run-script` (hacen `rollback` por defecto; pasar `--commit` para persistir).
- `rpc/` — Clientes externos contra la API de Odoo (XML-RPC, JSON-RPC, JSON-2 API en 19.0/20.0) y archivos `.http` para probar endpoints/controllers desde fuera del contenedor.
- `sql/` — Consultas PostgreSQL de introspección (`EXPLAIN ANALYZE`, `pg_locks`, `ir_model_data`, `ir_rule`, `ir_model_access`, constraints reales de tabla).
- `notes/` — Apuntes breves en Markdown por tema con links a la documentación oficial y diferencias observadas entre `18.0`, `19.0` y `20.0`.

## Uso rápido (desde `docker-odoo`)

```bash
# Levantar / inicializar instancia de referencia (ej. 18.0 en :8078)
./bin/workspace up ref-18
./bin/workspace run ref-18 odoo db-init

# Ejecutar un script interno con `env` (rollback por defecto)
./bin/workspace run ref-18 odoo run-script custom/scripts/<archivo>.py
./bin/workspace run ref-18 odoo run-script custom/scripts/<archivo>.py --commit

# Instalar o actualizar un módulo de addons/
./bin/workspace run ref-18 odoo install <modulo>
./bin/workspace run ref-18 odoo update <modulo>

# Lanzar una consulta SQL contra PostgreSQL de ref-odoo-18 (puerto 5478)
psql -h localhost -p 5478 -U odoo -d odoo -f workspaces/ref-odoo-18/custom/sql/<consulta>.sql

# Comparar o portar cambios entre versiones (18 -> 19 -> 20)
./bin/workspace diff ref-18 ref-19 --repo custom
./bin/workspace cherry-pick ref-18 ref-19 <commit> --repo custom
```

