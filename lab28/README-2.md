# Перенос данных PostgreSQL на отдельный диск

## Цель

Установить PostgreSQL в Debian, перенести каталог данных на отдельный смонтированный диск и убедиться, что сервер использует новый путь.

## Окружение

- **ОС:** Debian 13 (ARM64)
- **СУБД:** PostgreSQL 17
- **Подключение к ВМ:** `ssh -p 2222 lessons@127.0.0.1`
- **Отдельный раздел:** `/dev/sdb1` (7,3 ГБ), смонтирован в `/pstgrsql`
- **Старый каталог данных:** `/var/lib/postgresql/17/main`
- **Новый каталог данных:** `/pstgrsql/main`

## Ход работы

### 1. Установка PostgreSQL

```bash
sudo apt install postgresql
```

При установке был создан кластер PostgreSQL `17/main`.

### 2. Проверка дисков и исходного пути

```bash
lsblk
sudo -u postgres psql
```

В консоли PostgreSQL:

```sql
SHOW data_directory;
```

Изначально данные размещались в `/var/lib/postgresql/17/main`.

### 3. Остановка PostgreSQL

```bash
sudo systemctl stop postgresql
```

Остановка необходима для согласованного копирования файлов каталога данных.

### 4. Перенос файлов

```bash
sudo apt install rsync
sudo rsync -av /var/lib/postgresql/17/ /pstgrsql/
```

Команда скопировала каталог `main` на отдельный диск с сохранением атрибутов файлов.

### 5. Сохранение старого каталога

```bash
cd /var/lib/postgresql/17/
sudo mv main main.bk
```

Исходный каталог был переименован в `main.bk` как резервная копия.

### 6. Изменение конфигурации

```bash
sudo vim /etc/postgresql/17/main/postgresql.conf
```

В конфигурации настроен новый путь к данным:

```conf
data_directory = '/pstgrsql/main'
```

### 7. Запуск и проверка

```bash
sudo systemctl start postgresql
sudo -u postgres psql
```

Проверка:

```sql
SHOW data_directory;
```

Результат:

```text
/pstgrsql/main
```

## Ошибки в ходе работы

- **Permission denied** при использовании `rsync`, `mv` и `apt` без `sudo` — не хватало прав пользователя.
- **Access denied** при запуске и остановке PostgreSQL без `sudo` — управление системной службой требует дополнительных прав.
- **No such file or directory** при подключении через `psql` после первого запуска — сервер PostgreSQL не принимал локальные подключения; после повторного изменения конфигурации и перезапуска подключение заработало.

## Итог

PostgreSQL 17 установлен, его каталог данных перенесён с системного раздела на отдельный диск. Успешное подключение через `psql` и вывод `SHOW data_directory` подтвердили использование `/pstgrsql/main`.

**Практический смысл:** данные СУБД можно размещать отдельно от ОС для более удобного управления дисковым пространством и хранения данных.
