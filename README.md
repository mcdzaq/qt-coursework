# qt-coursework

Три небольших приложения на Qt 6 с общей темой: работа с файлами, с графикой и с сетью + БД. Лежат рядом, каждое — отдельный проект, собирается независимо.

## Что внутри

- `task1-restaurant/` — таблички блюд и ингредиентов, хранение в JSON.
- `task2-classdiagram/` — читает C++ заголовочный файл и рисует диаграмму классов с наследованием.
- `task3-chat/` — UDP-чат двух копий с журналом сообщений в PostgreSQL. Рядом лежит `docker-compose.yml` с самим Postgres.
- `assets/` — скриншоты и картинки.

## Сборка

Нужны Qt 6.8, CMake и Ninja. Из папки нужного проекта:

```bash
cmake -B build -G Ninja
cmake --build build
```

Для третьей задачи ещё нужен Docker - Postgres поднимается своим compose-файлом:

```bash
cd task3-chat
cp .env.example .env
docker compose up -d
```

## Ветки

`main` — стабильные этапы, `develop` — текущая работа, `feature/*` — по задачам.
