<div align="center" dir="rtl">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="540" alt="Papilio Tortoise">
  </picture>
  <h1>Papilio Tortoise</h1>
  <p dir="ltr">
    <a href="https://github.com/PapilioAPI/papilio-tortoise/blob/main/CHANGELOG.md"><img alt="Repository version 0.0.1" src="https://img.shields.io/badge/version-0.0.1-2458B8"></a>
    <a href="https://pypi.org/project/papilio-tortoise/"><img alt="PyPI" src="https://img.shields.io/pypi/v/papilio-tortoise?color=2458B8"></a>
    <a href="https://t.me/papilio_framework"><img alt="Papilio Telegram channel" src="https://img.shields.io/badge/Telegram-Papilio-26A5E4?logo=telegram&amp;logoColor=white"></a>
    <a href="https://pypi.org/project/papilio-tortoise/"><img alt="Python 3.13+" src="https://img.shields.io/badge/Python-3.13%2B-3776AB?logo=python&amp;logoColor=white"></a>
    <a href="https://github.com/PapilioAPI/papilio-tortoise/blob/main/LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-7C3AED"></a>
  </p>
  <p>
    <a href="https://github.com/PapilioAPI/papilio-tortoise/tree/main/docs">مستندات</a> ·
    <a href="https://github.com/PapilioAPI/papilio-tortoise/releases">انتشارها</a> ·
    <a href="https://github.com/PapilioAPI/papilio-tortoise/blob/main/CHANGELOG.md">تغییرات</a> ·
    <a href="https://github.com/PapilioAPI/papilio-tortoise/blob/main/CONTRIBUTING.md">مشارکت</a> ·
    <a href="https://github.com/PapilioAPI/papilio-tortoise/issues">گزارش مشکل</a> ·
    <a href="https://github.com/PapilioAPI/papilio-tortoise/blob/main/README.md">English</a>
  </p>
</div>

<div dir="rtl">

مدیریت مدل‌ها، کوئری‌ها، تراکنش‌ها و مهاجرت در Tortoise ORM.

اتصال‌ها را در context مدیریت کنید. برای یک جدول روی دو دیتابیس متفاوت در یک پردازش، نام اتصال‌ها را جدا انتخاب کنید.

## نصب

<div dir="ltr">

```sh
python -m pip install papilio-tortoise
```

</div>

## نمونهٔ استفاده

دو سفارش بسازید و یکی را در تراکنش تسویه کنید. نتیجهٔ جست‌وجو سفارش پرداخت‌نشدهٔ A-43 است.

<div dir="ltr">

```python
from asyncio import run

from papilio_tortoise import transactions
from papilio_tortoise.context import open_context
from papilio_tortoise.orm import Model, QuerySet, col
from papilio_tortoise.repos import Repo


class Order(Model):
    number: col.Field[str] = col.Char(24, primary_key=True)
    paid: col.Field[bool] = col.Bool(default=False)
    memo: col.Field[str | None] = col.Char(80, null=True)


class Orders(Repo[Order]):
    def unpaid(self) -> QuerySet[Order]:
        return self.model.filter(paid=False).order_by("number")


@transactions.atomic()
async def settle(orders: Orders, numbers: list[str]) -> int:
    count = await orders.update_by_pks(numbers, paid=True)
    return count


async def main() -> None:
    async with open_context(
        db_url="sqlite://:memory:",
        modules={"shop": [__name__]},
    ) as context:
        await context.generate_schemas()
        orders = Orders()

        async with transactions.atomic():
            await orders.create_many([Order(number="A-42"), Order(number="A-43")])
            changed = await settle(orders, ["A-42"])
            paid = await orders.get_by_pk("A-42")
            assert paid is not None
            unpaid = await orders.unpaid()
            print(changed, paid.paid, [order.number for order in unpaid])


if __name__ == "__main__":
    run(main())
```

</div>

## امکانات اختیاری

`dishka`

<div dir="ltr">

```sh
python -m pip install "papilio-tortoise[dishka]"
```

</div>

## راهنماهای کاربردی

- [Tortoise](https://github.com/PapilioAPI/papilio-tortoise/blob/main/docs/quickstart.md)
- [Tortoise ORM](https://github.com/PapilioAPI/papilio-tortoise/blob/main/docs/tortoise.md)

## بسته‌های مرتبط

[`papilio-sql`](https://github.com/PapilioAPI/papilio-sql) · [`papilio-sqlalchemy`](https://github.com/PapilioAPI/papilio-sqlalchemy) · [`papilio-oxyde`](https://github.com/PapilioAPI/papilio-oxyde) · [همهٔ بسته‌های Papilio](https://github.com/PapilioAPI/papilio/blob/main/README.fa.md#ابزارهای-اکوسیستم)

## مجوز

کد این پروژه با [مجوز MIT](https://github.com/PapilioAPI/papilio-tortoise/blob/main/LICENSE) منتشر می‌شود.

---

[معماری](https://github.com/PapilioAPI/papilio-tortoise/blob/main/ARCHITECTURE.md) · [مشارکت](https://github.com/PapilioAPI/papilio-tortoise/blob/main/CONTRIBUTING.md) · [امنیت](https://github.com/PapilioAPI/papilio-tortoise/blob/main/SECURITY.md)

</div>
