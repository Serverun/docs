---
title: نمونهٔ Dockerfile
description: Dockerfile آماده برای Node.js، Next.js، Python، Laravel و سایت‌های ایستا.
order: 60
---

هر نمونه را در ریشهٔ مخزن با نام `Dockerfile` ذخیره کنید. اگر کد پروژه در یک پوشهٔ دیگر است، موقع ساخت سرویس **مسیر Dockerfile** و **مسیر context** را درست کنید. [ساخت سرویس Docker](../create/docker-service.md) را ببینید.

کنار Dockerfile یک فایل `.dockerignore` هم بگذارید تا چیزهای اضافه وارد ایمیج نشوند و ساخت سریع‌تر شود:

```text
node_modules
.git
.env
```

## Node.js و Express

```dockerfile
FROM node:22-alpine
WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev

COPY . .
ENV NODE_ENV=production
EXPOSE 3000
CMD ["node", "server.js"]
```

برنامه باید روی `0.0.0.0` گوش بدهد، مثلاً `app.listen(3000, "0.0.0.0")`. اگر فایل اصلی‌تان اسم دیگری دارد، `server.js` را عوض کنید.

## Next.js

این نمونه از خروجی standalone خود Next.js استفاده می‌کند تا ایمیج کوچک بماند. اول در `next.config.js` این گزینه را اضافه کنید:

```js
module.exports = {
  output: "standalone",
};
```

بعد این Dockerfile را بگذارید:

```dockerfile
FROM node:22-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

FROM node:22-alpine AS build
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM node:22-alpine
WORKDIR /app
ENV NODE_ENV=production
ENV HOSTNAME=0.0.0.0
ENV PORT=3000
COPY --from=build /app/.next/standalone ./
COPY --from=build /app/.next/static ./.next/static
COPY --from=build /app/public ./public
EXPOSE 3000
CMD ["node", "server.js"]
```

اگر پروژه پوشهٔ `public` ندارد، خط مربوط به آن را پاک کنید.

متغیرهایی مثل `NEXT_PUBLIC_API_URL` را هم مثل بقیه در [متغیرهای محیطی](../manage/environment-variables.md) سرویس تعریف کنید. سروران متغیرها را هر جا لازم باشد به پروژه می‌رساند، پس لازم نیست آن‌ها را داخل Dockerfile بنویسید.

## Python با FastAPI

```dockerfile
FROM python:3.12-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

`uvicorn` باید در `requirements.txt` باشد. اگر اپلیکیشن در فایل دیگری است، `main:app` را عوض کنید.

## Python با Django

```dockerfile
FROM python:3.12-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
EXPOSE 8000
CMD ["gunicorn", "myproject.wsgi:application", "--bind", "0.0.0.0:8000"]
```

`gunicorn` را به `requirements.txt` اضافه کنید و `myproject` را با نام پروژهٔ Django خودتان عوض کنید. دامنهٔ سرویس را هم در `ALLOWED_HOSTS` بگذارید؛ بهتر است آن را از یک متغیر محیطی بخوانید.

## Laravel

```dockerfile
FROM composer:2 AS vendor
WORKDIR /app
COPY composer.json composer.lock ./
RUN composer install --no-dev --no-scripts --prefer-dist --no-interaction
COPY . .
RUN composer dump-autoload --optimize

FROM php:8.3-apache
RUN docker-php-ext-install pdo_mysql && a2enmod rewrite
ENV APACHE_DOCUMENT_ROOT=/var/www/html/public
RUN sed -ri -e 's!/var/www/html!${APACHE_DOCUMENT_ROOT}!g' /etc/apache2/sites-available/*.conf \
 && sed -ri -e 's!/var/www/!${APACHE_DOCUMENT_ROOT}!g' /etc/apache2/apache2.conf /etc/apache2/conf-available/*.conf

WORKDIR /var/www/html
COPY --from=vendor /app ./
RUN chown -R www-data:www-data storage bootstrap/cache
EXPOSE 80
```

متغیرهایی مثل `APP_KEY`، `APP_URL` و اطلاعات پایگاه داده را در متغیرهای محیطی بگذارید. اگر از PostgreSQL استفاده می‌کنید، به جای `pdo_mysql` افزونهٔ `pdo_pgsql` را نصب کنید که به بستهٔ `libpq-dev` هم نیاز دارد.

## سایت ایستا (React، Vue و مشابه)

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
```

اگر خروجی build در پوشه‌ای غیر از `dist` ساخته می‌شود، مثلاً `build`، مسیر را عوض کنید.

## ایمیج سبک‌تر، ساخت سریع‌تر

- از ایمیج‌های پایهٔ کوچک مثل `alpine` یا `slim` استفاده کنید.
- اول فایل‌های وابستگی (مثل `package.json`) را کپی و نصب کنید و بعد بقیهٔ کد را. این‌طوری تا وابستگی‌ها عوض نشوند، همان لایه دوباره استفاده می‌شود.
- با ساخت چندمرحله‌ای، ابزارهای ساخت را از ایمیج نهایی بیرون بگذارید. ایمیج کوچک‌تر فضای کمتری می‌گیرد و هزینهٔ ذخیره‌سازی هم کمتر می‌شود. [مصرف منابع](../manage/usage.md)
