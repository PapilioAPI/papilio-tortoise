<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="540" alt="Papilio Tortoise">
  </picture>
  <h1>Papilio Tortoise</h1>
  <p>Tortoise ORM contexts, repositories, transactions and migrations.</p>

[فارسی](README.fa.md) · [Verification plan](tests/README.md) · [MIT](LICENSE)

</div>

## Development status

This private scaffold provides an importable package for Python 3.13+.
The feature API is still in design.

[Existing implementation](https://github.com/PapilioAPI/papilio-db/tree/main/papilio_db/tortoise)

## Local installation

Run these commands from the repository root in a virtual environment.

```sh
python -m pip install .
python -c "import papilio_tortoise"
```

A successful import exits silently.
