# Papilio Tortoise guide

Configure Tortoise contexts, repositories, native query sets, migrations and transaction boundaries.

```python
from papilio_tortoise.orm import Model, col

class Book(Model):
    number: col.Field[str] = col.Char(24, primary_key=True)

assert Book(number="A").number == "A"
```

## Guides

- [Tortoise](quickstart.md)
- [Tortoise ORM](tortoise.md)

## Optional dependencies

- `dishka` — `dishka>=1.8,<2`

## Using multiple dialects

Use a distinct connection alias per dialect when connecting to the same table in one process. Tortoise caches executor statements using connection name, schema and table. Reusing an alias across different drivers can reuse SQL from the first driver. Pass a unique `connection_label` to Tortoise’s `generate_config` when creating each configuration.
