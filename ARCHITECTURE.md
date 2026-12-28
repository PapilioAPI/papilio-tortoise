# Papilio Tortoise architecture

Configure Tortoise contexts, repositories, native query sets, migrations and transaction boundaries.

## Usage boundary

Use a context to own connections. Give different dialects distinct connection aliases when using the same tables in one process.

## Package boundary

The repository builds `papilio_tortoise` from the directory of the same name at the repository root. Start at [the public API](papilio_tortoise/__init__.py).

The package groups its public code under `context`, `dialects`, `dishka`, `migrations`, `orm`, `repos`, `transactions`.

## Family dependencies

```mermaid
graph LR
    papilio-tortoise --> papilio-sql

```

## Import migration

This project owns the `tortoise` functionality extracted from `papilio-db`. Import it through `papilio_tortoise`. [See usage](docs/README.md).
