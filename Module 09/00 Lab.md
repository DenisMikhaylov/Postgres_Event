# Лабораторная работа: Аудит в Postgres Pro Enterprise 13 с расширением pg_proaudit

**Продолжительность:** 2 академических часа (90–120 минут)
**Цель работы:** освоить установку и настройку расширения `pg_proaudit`, научиться создавать правила аудита для ролей и объектов, сохранять настройки в конфигурационный файл и управлять записью событий аудита. Каждый параметр, используемый в запросах и конфигурации, сопровождается описанием назначения, допустимых значений и значения по умолчанию.

**Необходимое оборудование:** виртуальная машина или сервер с Postgres Pro Enterprise 13, доступ к терминалу, клиент `psql`, права суперпользователя.

---

## Теоретическая справка (кратко)

**`pg_proaudit`** — встроенное расширение Postgres Pro Enterprise для регистрации событий безопасности. Оно работает **параллельно** со стандартными средствами протоколирования PostgreSQL и **не зависит от них**: при запуске сервера `pg_proaudit` запускает специальный фоновый процесс, который записывает события безопасности в отдельный журнал.

**Возможности:** регистрация команд DDL, DCL, DML, событий аутентификации/отключения, а также всех команд, выполняемых определённым пользователем. События могут записываться в CSV-файлы, CEF-файлы или syslog.

**Правила аудита** задаются функциями `pg_proaudit_set_rule()` и `pg_proaudit_remove_rule()`. Правила хранятся в файле `pg_proaudit.conf` в каталоге данных кластера (`PGDATA`). Изменения, сделанные через SQL-функции, **не сохраняются автоматически** — для этого необходимо вызвать `pg_proaudit_save()`. Без сохранения настройки будут потеряны после перезапуска сервера.

**Представление `pg_proaudit_settings`** отображает текущие правила аудита, даже если они ещё не сохранены в файл.

---

## Задание 1. Подготовка среды и включение pg_proaudit (10 минут)

**Цель:** настроить сервер для работы `pg_proaudit` и создать тестовую базу данных.

1. Подключитесь к серверу и проверьте версию СУБД:

   ```sql
   SELECT version();
   ```

2. Создайте отдельную базу данных для лабораторной работы:

   ```sql
   CREATE DATABASE lab_audit;
   \c lab_audit
   ```

3. Добавьте `pg_proaudit` в `shared_preload_libraries` в файле `postgresql.conf`:

   ```ini
   shared_preload_libraries = 'pg_proaudit'
   ```

   **Описание параметра `shared_preload_libraries` (string):** список библиотек, загружаемых при старте сервера. Для `pg_proaudit` необходимо указать `'pg_proaudit'`. По умолчанию пусто. **Требуется перезапуск сервера**.

4. Перезапустите сервер и проверьте, что библиотека загружена:

   ```sql
   SHOW shared_preload_libraries;
   ```

5. Создайте расширение в базе данных `lab_audit`:

   ```sql
   CREATE EXTENSION pg_proaudit;
   ```

   **Описание команды `CREATE EXTENSION`:** устанавливает расширение в текущую базу данных. `pg_proaudit` — имя расширения. Расширение необходимо создавать в каждой базе данных, где планируется регистрировать события.

6. Проверьте установку:

   ```sql
   \dx pg_proaudit
   ```

7. Создайте тестовую таблицу для аудита:

   ```sql
   CREATE TABLE app_table (id serial PRIMARY KEY, name text);
   INSERT INTO app_table (name) SELECT 'Item ' || i FROM generate_series(1, 100) AS i;
   ```

---

## Задание 2. Аудит ролей и объектов: создание правил (30 минут)

**Цель:** освоить функцию `pg_proaudit_set_rule()` и все её аргументы, а также научиться создавать правила для разных классов событий.

### 2.1. Функция `pg_proaudit_set_rule()`

```sql
pg_proaudit_set_rule(db_name text, event_type text, object_type text, object_name text, role_name text, comment text)
```

**Описание аргументов:**

| Аргумент | Назначение | Допустимые значения |
|---|---|---|
| **`db_name`** | Имя базы данных, для которой устанавливается правило. | Текст. Сравнение регистронезависимое. |
| **`event_type`** | Тип событий, которые должны регистрироваться. | Имена операторов SQL, а также `AUTHENTICATE`, `DISCONNECT`, `SET`, `RESET`. Значение `ALL`, `NULL` или пустая строка включает регистрацию всех возможных событий для объектов заданного типа. Поддерживаются классы событий: `ALL_DDL`, `ALL_DDL_NONTEMP`, `ALL_DML`, `ALL_DML_NONTEMP`, `ALL_MOD`, `ALL_PROC`, `ALL_ROLE`, `MISC`. |
| **`object_type`** | Тип объектов, для которых регистрируются события. | `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `FOREIGN TABLE`, `SEQUENCE`, `FUNCTION`, `COMPOSITE TYPE`, `ROLE`, `SCHEMA`, `TABLESPACE`, `DATABASE`, `EVENT TRIGGER`, `PREPARED STATEMENT`, `TOAST TABLE` и др. Значение `ALL`, `NULL` или пустая строка — все типы объектов. Для событий `AUTHENTICATE`, `DISCONNECT`, `SET`, `RESET` необходимо передавать `NULL`. Для действий с пользователями (например, `CREATE USER`) в качестве типа нужно передавать `ROLE`. |
| **`object_name`** | Имя объекта. | Текст. Сравнение регистронезависимое. `NULL` или пустая строка — все объекты. |
| **`role_name`** | Имя роли, для которой задаётся правило. | Текст. Сравнение регистронезависимое. `NULL` или пустая строка — все роли. Значение `current_role()` — текущая роль. |
| **`comment`** | Комментарий к правилу. | Текст. Не влияет на выполнение правила и не отражается в журнале. |

### 2.2. Практические шаги

1. **Регистрация аутентификации и отключений в текущей базе данных:**

   ```sql
   SELECT pg_proaudit_set_rule(current_database(), 'AUTHENTICATE', NULL, NULL, NULL,
       'Any authentication in the current DB');
   SELECT pg_proaudit_set_rule(current_database(), 'DISCONNECT', NULL, NULL, NULL,
       'Any disconnect from the current DB');
   ```

   **Описание:** `current_database()` — функция, возвращающая имя текущей базы данных. `event_type = 'AUTHENTICATE'` — регистрировать события аутентификации. `object_type = NULL` — обязательно для событий аутентификации. `role_name = NULL` — для всех ролей.

2. **Регистрация всех операций с таблицами:**

   ```sql
   SELECT pg_proaudit_set_rule(current_database(), 'ALL', 'TABLE', NULL, NULL,
       'Any operations with any table in the current DB');
   ```

   **Описание:** `event_type = 'ALL'` — все возможные события для объектов типа `TABLE` (включая `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `COPY`, `CREATE`, `ALTER`, `DROP`).

3. **Регистрация всех действий пользователя `postgres`:**

   ```sql
   SELECT pg_proaudit_set_rule(current_database(), 'ALL', NULL, NULL, 'postgres',
       'Any operation by postgres user');
   ```

4. **Регистрация всех операций с конкретной таблицей:**

   ```sql
   SELECT pg_proaudit_set_rule(current_database(), 'ALL', NULL, 'public.app_table', NULL,
       'All operations on app_table');
   ```

5. **Просмотр текущих правил:**

   ```sql
   SELECT * FROM pg_proaudit_settings;
   ```

   **Описание представления `pg_proaudit_settings`:** столбцы `db_name`, `event_type`, `object_type`, `object_name`, `role_name`, `comment`. Отображает правила, даже если они ещё не сохранены в файл.

6. **Самостоятельное задание:** создайте правило для регистрации всех DDL-команд (`event_type = 'ALL_DDL'`) в текущей базе данных. Объясните, какие операции попадают под класс `ALL_DDL` (согласно документации, это `CREATE`, `ALTER`, `DROP` для любого объекта, кроме хранимых процедур и функций).

---

## Задание 3. Удаление правил и сброс (15 минут)

**Цель:** освоить функции `pg_proaudit_remove_rule()` и `pg_proaudit_reset()`.

### 3.1. Функции управления правилами

| Функция | Назначение | Аргументы |
|---|---|---|
| **`pg_proaudit_remove_rule(db_name text, event_type text, object_type text, object_name text, role_name text)`** | Удаляет конкретное правило с заданными параметрами. | Те же, что у `pg_proaudit_set_rule`, кроме `comment`. |
| **`pg_proaudit_reset()`** | Удаляет **все** правила регистрации событий. | — |

**Важно:** после вызова `pg_proaudit_remove_rule()` или `pg_proaudit_reset()` для сохранения изменений в файле `pg_proaudit.conf` необходимо вызвать `pg_proaudit_save()`.

### 3.2. Практические шаги

1. Удалите одно из созданных ранее правил (например, правило для таблицы `app_table`):

   ```sql
   SELECT pg_proaudit_remove_rule(current_database(), 'ALL', NULL, 'public.app_table', NULL);
   ```

2. Проверьте, что правило удалено:

   ```sql
   SELECT * FROM pg_proaudit_settings;
   ```

3. **Самостоятельное задание:** вызовите `pg_proaudit_reset()` и убедитесь, что все правила удалены. Затем восстановите несколько правил (например, для `AUTHENTICATE` и `ALL` с типом `TABLE`) и не забудьте вызвать `pg_proaudit_save()`.

---

## Задание 4. Сохранение настроек (15 минут)

**Цель:** освоить функции `pg_proaudit_save()` и `pg_proaudit_reload()`, а также понять, почему настройки теряются после перезапуска.

### 4.1. Функции сохранения и загрузки

| Функция | Назначение | Аргументы |
|---|---|---|
| **`pg_proaudit_save()`** | Сохраняет правила регистрации из памяти в файл `pg_proaudit.conf`. | — |
| **`pg_proaudit_reload()`** | Считывает конфигурацию из файла `pg_proaudit.conf`. | — |

**Важно:** настройки аудита, произведённые вызовами функций `pg_proaudit_set_rule()` и `pg_proaudit_remove_rule()`, **будут потеряны после перезагрузки сервера**, если не сохранить их в файле `pg_proaudit.conf`. При запуске сервера настройки из файла считываются автоматически.

### 4.2. Практические шаги

1. Создайте несколько правил (если они ещё не созданы) и **не вызывайте** `pg_proaudit_save()`.

2. Перезапустите сервер (`pg-setup restart` или `systemctl restart postgrespro-ent-13`) и проверьте `pg_proaudit_settings`. Убедитесь, что правила **исчезли**.

3. Создайте правила заново и вызовите:

   ```sql
   SELECT pg_proaudit_save();
   ```

4. Перезапустите сервер и убедитесь, что правила **сохранились**.

5. **Самостоятельное задание:** отредактируйте файл `pg_proaudit.conf` напрямую (например, добавьте комментарий или измените правило), затем вызовите `pg_proaudit_reload()` и проверьте, применились ли изменения. Объясните, в каких случаях используется `pg_proaudit_reload()`.

---

## Задание 5. Запись событий аудита: параметры конфигурации (20 минут)

**Цель:** освоить параметры конфигурации `pg_proaudit`, управляющие записью событий.

### 5.1. Сводная таблица параметров

| Параметр | Назначение | Допустимые значения | По умолчанию | Перезапуск |
|---|---|---|---|---|
| **`pg_proaudit.log_destination`** (string) | Определяет способ регистрации событий. Можно указать одно или несколько значений через запятую. | `csvlog` — запись в CSV-файл; `ceflog` — запись в CEF-файл; `syslog` — запись в syslog; `cefsyslog` — запись в CEF-формате в syslog. Примечание: `syslog` и `cefsyslog` взаимоисключающи; если указаны оба, `cefsyslog` имеет приоритет. | `csvlog` | Нет (применяется через `pg_reload_conf()`) |
| **`pg_proaudit.log_catalog_access`** (boolean) | Регистрировать ли доступ к объектам системного каталога в схеме `pg_catalog`. При `off` события не регистрируются, даже если есть правила для `CATALOG RELATION`, `CATALOG FUNCTION` или `ALL`. Не рекомендуется включать без необходимости — это может повлиять на производительность. | `on`, `off` | `off` | Нет |
| **`pg_proaudit.log_command_text`** (boolean) | Записывать ли текст SQL-команды для событий безопасности. | `on`, `off` | `on` | Нет |
| **`pg_proaudit.log_directory`** (string) | Путь к каталогу для хранения CSV- и CEF-файлов журналов. Может быть абсолютным или относительно `PGDATA`. Используется, если `log_destination` содержит `csvlog` или `ceflog`. | Текст | `pg_proaudit` | Нет |
| **`pg_proaudit.log_filename`** (string) | Шаблон имён файлов журналов. Может содержать `%`-последовательности, аналогичные `strftime`. Используется для `csvlog`/`ceflog`. | Текст | `postgresql-%Y-%m-%d_%H%M%S.log` | Нет |
| **`pg_proaudit.log_rotation_size`** (integer) | Максимальный размер файла журнала в килобайтах. При достижении создаётся новый файл. Если `0`, создание новых файлов по размеру отключается. Используется для `csvlog`/`ceflog`. | Целое число, КБ | `10MB` | Нет |
| **`pg_proaudit.log_rotation_age`** (integer) | Максимальное время жизни файла журнала в минутах. По истечении создаётся новый файл. Если `0`, создание по времени отключается. Используется для `csvlog`/`ceflog`. | Целое число, минуты | `1 day` (1440 минут) | Нет |
| **`pg_proaudit.log_truncate_on_rotation`** (boolean) | Усекать ли файл журнала при переключении на уже существующий файл. Если `off`, запись продолжается в конец файла. Используется для `csvlog`/`ceflog`. | `on`, `off` | `off` | Нет |
| **`pg_proaudit.log_rows`** (boolean) | Записывать ли количество строк, затронутых SQL-командой. Используется для `csvlog`/`ceflog`. | `on`, `off` | `off` | Нет |
| **`pg_proaudit.max_rules_count`** (integer) | Максимально допустимое количество правил аудита. Для вступления изменений в силу требуется **перезапуск сервера**. | Целое число | `500` | **Да** |

### 5.2. Практические шаги

1. Проверьте текущие значения параметров:

   ```sql
   SHOW pg_proaudit.log_destination;
   SHOW pg_proaudit.log_directory;
   SHOW pg_proaudit.log_filename;
   SHOW pg_proaudit.log_rotation_size;
   SHOW pg_proaudit.log_rotation_age;
   SHOW pg_proaudit.log_command_text;
   SHOW pg_proaudit.log_rows;
   ```

2. Настройте запись в CSV-файлы с ротацией по времени (раз в сутки) и отключите ротацию по размеру:

   ```sql
   ALTER SYSTEM SET pg_proaudit.log_destination = 'csvlog';
   ALTER SYSTEM SET pg_proaudit.log_directory = 'audit';
   ALTER SYSTEM SET pg_proaudit.log_filename = 'audit-%u.csv';
   ALTER SYSTEM SET pg_proaudit.log_rotation_age = 1440;
   ALTER SYSTEM SET pg_proaudit.log_rotation_size = 0;
   ALTER SYSTEM SET pg_proaudit.log_truncate_on_rotation = on;
   ALTER SYSTEM SET pg_proaudit.log_command_text = on;
   ALTER SYSTEM SET pg_proaudit.log_rows = on;
   SELECT pg_reload_conf();
   ```

   **Описание значений:** `log_filename = 'audit-%u.csv'` — `%u` означает номер дня недели (1–7), что позволяет создать семь файлов и переключаться между ними. `log_rotation_age = 1440` — 1440 минут = 1 сутки. `log_rotation_size = 0` — отключает ротацию по размеру. `log_truncate_on_rotation = on` — при переключении на существующий файл он будет усечён.

3. Создайте файлы для каждого дня недели (от имени операционной системы):

   ```bash
   touch $PGDATA/audit/audit-1.csv ... $PGDATA/audit/audit-7.csv
   chmod 600 $PGDATA/audit/audit-*.csv
   ```

4. Выполните несколько операций (например, `CREATE TABLE`, `SELECT`, `INSERT`) и проверьте, что события записываются в CSV-файл.

5. **Самостоятельное задание:** включите `pg_proaudit.log_catalog_access = on`, выполните запрос к системному каталогу (например, `SELECT * FROM pg_class LIMIT 1`) и проверьте, появились ли записи в журнале. Объясните, почему этот параметр не рекомендуется включать без необходимости.

---

## Задание 6. Просмотр журнала событий аудита (15 минут)

**Цель:** освоить чтение CSV-журнала аудита средствами SQL с помощью `file_fdw`.

### 6.1. Создание внешней таблицы для чтения журнала

Файлы журналов событий безопасности — это текстовые файлы, которые можно просматривать средствами операционной системы. Для доступа к ним на уровне SQL используется расширение `file_fdw`.

1. Установите расширение и создайте внешний сервер:

   ```sql
   CREATE EXTENSION file_fdw;
   CREATE SERVER pg_proauditlog FOREIGN DATA WRAPPER file_fdw;
   ```

2. Создайте внешнюю таблицу, указав абсолютный путь к CSV-файлу:

   ```sql
   CREATE FOREIGN TABLE pg_proaudit_log (
       log_time timestamp(3) with time zone,
       current_usr_name text,
       database_name text,
       session_pid text,
       error_severity text,
       session_line_num bigint,
       session_line_subcommand_num bigint,
       event_type text,
       object_type text,
       object_name text,
       status text,
       error_message text,
       query_text text,
       query_args text,
       session_usr_name text,
       uuid text,
       xid text,
       vxid text
   ) SERVER pg_proauditlog
   OPTIONS (filename '/полный/путь/к/$PGDATA/audit/audit-1.csv', FORMAT 'csv');
   ```

   **Описание полей:** `log_time` — дата и время события; `current_usr_name` — имя пользователя; `database_name` — имя базы данных; `session_pid` — PID серверного процесса; `error_severity` — уровень важности (`INFO` или `ERROR`); `event_type` — имя оператора или события; `object_type` — тип объекта; `object_name` — имя объекта; `status` — результат (`SUCCESS` или `FAILURE`); `query_text` — текст SQL-команды; `uuid` — уникальный ID события (UUIDv7).

3. Выполните запрос к внешней таблице:

   ```sql
   SELECT log_time, current_usr_name, event_type, object_type, object_name, status, query_text
   FROM pg_proaudit_log
   ORDER BY log_time DESC
   LIMIT 20;
   ```

4. **Самостоятельное задание:** создайте внешние таблицы для всех семи файлов (по дням недели) и выполните объединённый запрос с `UNION ALL`. Объясните, как можно организовать хранение и анализ журналов за длительный период.

---

## Задание 7. Комплексное задание (10 минут)

**Цель:** объединить все изученные механизмы в одном сценарии.

Напишите сценарий, который:

1. Создаёт правила аудита для:
   - аутентификации в базе `lab_audit`;
   - всех DDL-команд (`ALL_DDL`);
   - всех операций с таблицей `app_table`.
2. Сохраняет правила в файл `pg_proaudit.conf`.
3. Настраивает запись событий в CSV-файл с ротацией раз в сутки.
4. Выполняет несколько операций: `CREATE TABLE`, `INSERT`, `SELECT`, `DROP TABLE`.
5. Проверяет журнал аудита через внешнюю таблицу `pg_proaudit_log` и убеждается, что все события зарегистрированы.

**Ожидаемый результат:** в журнале должны присутствовать записи о `AUTHENTICATE`, DDL-операциях и операциях с `app_table` со статусом `SUCCESS` или `FAILURE`.

