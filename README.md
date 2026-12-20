# BookSwap

[Русская версия ↓](#на-русском)

A full-stack web application for browsing book listings and arranging exchanges.

## What it demonstrates

- A React and TypeScript frontend built with Vite.
- An ASP.NET Core 8 API with controllers for listings, exchanges, and messages.
- PostgreSQL persistence through Entity Framework Core, optional Redis caching, and a SignalR chat hub.

## How to explore

Start with `frontend/package.json` for frontend commands and `backend/BookSwap.Api/Program.cs` for the API entry point. The root Compose file describes the web, API, PostgreSQL, and Redis services.

## Scope

Review and replace development settings with your own local configuration before starting the stack. This documentation update was checked against the source; the stack was not run.

## На русском

Веб-приложение с клиентской и серверной частями для просмотра объявлений о книгах и организации обменов.

### Что здесь показано

- Клиентская часть на React и TypeScript со сборкой через Vite.
- API на ASP.NET Core 8 с контроллерами объявлений, обменов и сообщений.
- Хранение данных в PostgreSQL через Entity Framework Core, опциональное кеширование в Redis и чат на SignalR.

### Как посмотреть

Команды клиентской части описаны в `frontend/package.json`. Точка входа API находится в `backend/BookSwap.Api/Program.cs`. Файл Compose в корне описывает клиентскую часть, API, PostgreSQL и Redis.

### Ограничения

Перед запуском проверьте настройки разработки и замените их своими локальными значениями. Документация сверена с исходниками; сервисы не запускались.
