<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="540" alt="Papilio Tortoise">
  </picture>
  <h1>Papilio Tortoise</h1>
</div>

[English](README.md) · [راهنما](docs/README.md) · [معماری](ARCHITECTURE.md) · [مشارکت](CONTRIBUTING.md) · [امنیت](SECURITY.md) · [MIT](LICENSE)

مدیریت مدل‌ها، کوئری‌ها، تراکنش‌ها و مهاجرت در Tortoise ORM.

اتصال‌ها را در context مدیریت کنید. برای یک جدول روی دو دیتابیس متفاوت در یک پردازش، نام اتصال‌ها را جدا انتخاب کنید.

## نصب از سورس

نسخهٔ توسعه • پایتون >=3.13. در محیط مجازی و از ریشهٔ مخزن اجرا کنید.

```sh
python -m pip install "papilio-helpers @ git+https://github.com/PapilioAPI/papilio-helpers.git@main" "papilio-sql @ git+https://github.com/PapilioAPI/papilio-sql.git@main" .
```

وابستگی‌های خانواده از شاخهٔ اصلی دریافت می‌شوند. برای نصب تکرارپذیر، شناسهٔ کامیت را جایگزین `main` کنید.

## نمونه

```python
from papilio_tortoise.orm import Model, col

class Book(Model):
    number: col.Field[str] = col.Char(24, primary_key=True)

assert Book(number="A").number == "A"
```

## امکانات اختیاری

`dishka`

نمونهٔ نصب

```sh
python -m pip install "papilio-helpers @ git+https://github.com/PapilioAPI/papilio-helpers.git@main" "papilio-sql @ git+https://github.com/PapilioAPI/papilio-sql.git@main" ".[dishka]"
```

[راهنمای استفاده و تنظیمات](docs/README.md) · [GitHub Issues](https://github.com/PapilioAPI/papilio-tortoise/issues)
