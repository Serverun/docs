---
title: ساخت
description: سرویس Docker یا Docker Compose را از روی مخزن کد بسازید و از بیرون به آن دسترسی داشته باشید.
order: 41
---

اولین قدم، ساختن سرویس است. اگر پروژه‌تان یک Dockerfile دارد، سرویس Docker بسازید. اگر چند سرویس را با یک فایل Compose کنار هم تعریف کرده‌اید، سرویس Docker Compose را انتخاب کنید. هر دو راه چند دقیقه بیشتر طول نمی‌کشند.

## سرویس Docker

- [ساخت سرویس Docker](./docker-service.md)
- [پورت، endpoint و دامنه](./docker-ports-and-access.md)

## سرویس Docker Compose

- [ساخت سرویس Docker Compose](./compose-service.md)
- [سرویس‌ها، endpointها و شبکهٔ داخلی](./compose-services-and-access.md)

## هنوز Dockerfile ندارید؟

از [نمونه‌های Dockerfile](../examples/dockerfile.md) و [نمونهٔ فایل Compose](../examples/compose.md) شروع کنید.

## به مشکل خوردید؟

جواب مشکلات رایج هر دو نوع سرویس در [سؤالات رایج Docker و Compose](./faq.md) آمده است.

سرویس که بالا آمد، کارهای روزمره مثل متغیرهای محیطی، استقرار دوباره، لاگ‌ها و خاموش و روشن کردن در بخش [مدیریت](../manage/index.md) آمده است.
