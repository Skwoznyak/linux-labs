# Лабораторная работа №2 — PostgreSQL: пользователи, права доступа и SQL

## Цель

Научиться создавать базу данных и пользователя в PostgreSQL, выдавать права на базу и схему, подключаться от имени нового пользователя, создавать таблицы и выполнять простые SQL-запросы.

## Окружение

- ОС: Debian 13
- СУБД: PostgreSQL 17.11
- База данных: `superheroes`
- Итоговый пользователь: `admin_hero`
- Схема: `public`
- Таблица: `herolist`

## Ход работы

### 1. Вход в PostgreSQL от администратора

```bash
sudo -u postgres psql
```

В консоли PostgreSQL создал базу:

```sql
CREATE DATABASE superheroes;
```

### 2. Создание первого пользователя и проверка подключения

```sql
CREATE USER nikFury WITH PASSWORD 'qwerty';
GRANT ALL PRIVILEGES ON DATABASE superheroes TO nikFury;
```

Попытка подключиться через `-U nikFury` завершилась ошибкой аутентификации:

```bash
psql --username nikFury --password --host localhost superheroes
```

Причина: PostgreSQL приводит **не заключённые в двойные кавычки SQL-идентификаторы** к нижнему регистру. Команда `CREATE USER nikFury` создала роль `nikfury`, что подтвердилось командой `\du`.

Подключение под именем в нижнем регистре прошло успешно:

```bash
psql --username nikfury --password --host localhost superheroes
```

Командой `\conninfo` проверил активное подключение: база `superheroes`, пользователь `nikfury`, `localhost`, порт `5432`, SSL.

### 3. Ошибка при создании таблицы

```sql
CREATE TABLE herolist (
    id SERIAL PRIMARY KEY,
    name VARCHAR(20),
    surname VARCHAR(20),
    age INTEGER
);
```

Получена ошибка:

```text
ERROR: permission denied for schema public
```

`GRANT ALL PRIVILEGES ON DATABASE` даёт права **на базу** (`CONNECT`, `CREATE` для создания схем, `TEMPORARY`), но не разрешает автоматически создавать таблицы в существующей схеме `public`. Для этого нужны права на саму схему. В PostgreSQL 15+ право `CREATE` на `public` по умолчанию не выдаётся всем пользователям.

### 4. Замена пользователя

Проверил список ролей:

```sql
\du
```

Отозвал права у первоначального пользователя и удалил его:

```sql
REVOKE ALL PRIVILEGES ON DATABASE superheroes FROM nikfury;
DROP USER nikfury;
```

Создал нового пользователя и выдал ему права на базу:

```sql
CREATE USER admin_hero WITH PASSWORD 'qwerty';
GRANT ALL PRIVILEGES ON DATABASE superheroes TO admin_hero;
```

Подключение к базе под `admin_hero` прошло успешно, но создание таблицы по-прежнему завершалось ошибкой `permission denied for schema public`.

### 5. Выдача прав на схему в правильной базе

Сначала была выполнена команда:

```bash
sudo -u postgres psql
```

```sql
GRANT ALL PRIVILEGES ON SCHEMA public TO admin_hero;
```

Она вернула `GRANT`, но **не решила проблему**: подключение без `-d` открыло служебную базу `postgres`, и права были выданы на её схему `public`, а не на схему в `superheroes`.

Исправление — подключиться администратором именно к целевой базе:

```bash
sudo -u postgres psql -d superheroes
```

```sql
GRANT ALL ON SCHEMA public TO admin_hero;
```

На схему PostgreSQL можно выдавать `USAGE` и `CREATE`; запись `ALL` в этом случае включает оба права. После этого создание таблицы заработало.

> **Важно:** `sudo` перед `psql -U admin_hero -h localhost` не требуется: права Linux `root` не превращают роль PostgreSQL `admin_hero` в суперпользователя.

### 6. Создание таблицы и добавление данных

Подключился под новым пользователем:

```bash
psql -U admin_hero -W -h localhost -d superheroes
```

Создал таблицу:

```sql
CREATE TABLE herolist (
    id SERIAL PRIMARY KEY,
    name VARCHAR(20),
    surname VARCHAR(20),
    age INTEGER
);
```

Ответ сервера: `CREATE TABLE`.

Добавил две записи:

```sql
INSERT INTO herolist VALUES (1, 'Piter', 'Parker', 22);
INSERT INTO herolist VALUES (2, 'Tony', 'Stark', 43);
```

Обе команды завершились результатом `INSERT 0 1`.

### 7. Проверка запросами SELECT

Все строки:

```sql
SELECT * FROM herolist;
```

| id | name | surname | age |
|---:|---|---|---:|
| 1 | Piter | Parker | 22 |
| 2 | Tony | Stark | 43 |

Выбор отдельных столбцов:

```sql
SELECT name, age FROM herolist;
```

| name | age |
|---|---:|
| Piter | 22 |
| Tony | 43 |

## Ошибки и причины

| Ошибка | Причина | Решение |
|---|---|---|
| `sudo: unknown user postres` | Опечатка в системном имени `postgres` | `sudo -u postgres psql` |
| `password authentication failed for user "nikFury"` | Роль была создана как `nikfury` (в нижнем регистре) | Подключаться через `-U nikfury` |
| `permission denied for schema public` | Права на базу не дают автоматически `CREATE` на схему | Выдать права на `public` в нужной базе |
| `GRANT` выполнен, но ошибка сохранилась | Права выданы на `public` в базе `postgres` | `sudo -u postgres psql -d superheroes` и повторный `GRANT` |

## Итог

В лабораторной работе была создана база `superheroes`, настроен доступ пользователя `admin_hero`, выданы необходимые права на схему `public`, создана таблица `herolist`, добавлены две записи и проверены запросы `SELECT`.

**Главный вывод:** права на базу данных и права на схему — разные уровни доступа. `GRANT ALL ON DATABASE` не заменяет `GRANT ... ON SCHEMA`, а команды настройки схемы необходимо выполнять в правильной базе данных.

> Пароль `qwerty` использован только для учебного стенда. Для реального сервиса нужен надёжный секрет, который не следует хранить в README или коде.
