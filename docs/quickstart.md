# Tortoise

> Development checkout · [Install from source](../README.md#install-from-source) first. Use the matching checkout for any Papilio package named in the examples.

## Open a Tortoise context

Install the extra with `python -m pip install 'papilio-tortoise'`.
Given Tortoise models in `db.py` files under `app/orders`, use the shared
discovery helper to select their module names. Open the context at the
application's resource boundary and use the native connection inside it.

```python
from asyncio import run

from papilio_sql.discovery import find_files
from papilio_tortoise.context import open_context


async def main() -> None:
    modules = find_files("app/orders", filename="db.py")
    async with open_context(
        db_url="sqlite://orders.db",
        modules={"orders": modules},
    ) as orm:
        client = orm.db()
        rows = await client.execute_query_dict("SELECT 1 AS alive")
        print(rows)


if __name__ == "__main__":
    run(main())
```

The app label is `orders`. Module names, loaded module objects, or a native
`TortoiseConfig` or configuration dictionary are supported. Each
`open_context()` call owns a fresh native context and closes its connections on
exit. Child tasks can use their inherited context while the owner is active.
Applications own schema changes and install drivers for non-SQLite databases
separately.

See the [Tortoise guide](tortoise.md) for typed models, repositories,
transactions, Dishka, migrations, and the six database backends.
