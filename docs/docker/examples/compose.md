---
title: نمونهٔ فایل Compose
description: یک وب‌اپ با PostgreSQL، ولوم برای داده‌ها و بررسی سلامت، آمادهٔ استقرار در سروران.
order: 61
---

این نمونه یک وب‌اپ را کنار یک پایگاه دادهٔ PostgreSQL اجرا می‌کند. داده‌های پایگاه داده و فایل‌های آپلودی در ولوم نگه داشته می‌شوند تا با استقرار دوباره پاک نشوند. فایل را در ریشهٔ مخزن با نام `compose.yaml` ذخیره کنید.

```yaml
services:
  web:
    build: .
    environment:
      DATABASE_URL: postgres://app:${DB_PASSWORD}@db:5432/app
    volumes:
      - uploads:/app/uploads
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:17
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: app
    volumes:
      - db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  db-data:
  uploads:
```

## این فایل چه می‌کند؟

- **web** از روی Dockerfile همین مخزن ساخته می‌شود. برای Dockerfile آن، [نمونه‌های Dockerfile](./dockerfile.md) را ببینید.
- **web** با نام سرویس `db` به پایگاه داده وصل می‌شود، نه با `localhost`.
- **db** از ایمیج رسمی PostgreSQL ساخته می‌شود و سروران پشتیبان‌گیری خودکارش را پیشنهاد می‌دهد. [پشتیبان‌گیری پایگاه داده](../manage/database-backups.md)
- **depends_on** کاری می‌کند که web فقط بعد از سالم شدن db شروع شود. [بررسی سلامت](../manage/health-checks.md)
- **volumes** داده‌های پایگاه داده و آپلودها را ماندگار می‌کند. از ولوم `uploads` می‌توانید [جداگانه پشتیبان بگیرید](../manage/volume-backups.md).

## موقع ساخت در سروران

1. در مرحلهٔ متغیرهای محیطی، `DB_PASSWORD` را با یک رمز طولانی برای **همه سرویس‌ها** تعریف کنید. سروران عبارت `${DB_PASSWORD}` را خودش پر نمی‌کند و باید متغیرش را تعریف کرده باشید.
2. در مرحلهٔ endpointها، **web** را HTTP بگذارید و **db** را private.
3. **ثبت تنظیمات و استقرار** را بزنید.

جزئیات هر مرحله در [ساخت سرویس Docker Compose](../create/compose-service.md) آمده است.
