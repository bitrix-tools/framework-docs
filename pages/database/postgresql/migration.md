---
title: Как перейти с MySQL на PostgreSQL
description: 'Как перейти с MySQL на PostgreSQL. Работа с базой данных в Bitrix Framework: миграция, настройка подключения и перенос данных.'
---

Перед переносом данных из MySQL в [PostgreSQL](https://postgrespro.ru) подготовьте окружение, проверьте ограничения и выберите способ миграции: через мастер или командную строку.

PostgreSQL поддерживается в лицензии Битрикс24 [Энтерпрайз для Постгрес](https://www.1c-bitrix.ru/buy/products/b24.php) и в лицензии *1С-Битрикс: Управление сайтом* [Энтерпрайз для Постгрес](https://www.1c-bitrix.ru/buy/products/cms.php).

## Подготовить окружение

Перед миграцией установите и настройте PostgreSQL. Используйте BitrixVM или инструкцию по настройке окружения для вашей операционной системы. Для локального окружения на macOS используйте статью [Установка PostgreSQL на macOS](./installation-macos.md).

### BitrixVM

BitrixVM версии 9.0.8 и выше включает PostgreSQL 13.x по умолчанию. С версии 26.1300.0 главного модуля система обновлений предупреждает о PostgreSQL ниже 15. Обновите PostgreSQL до версии 15.x или 16.x через [меню виртуальной машины](https://dev.1c-bitrix.ru/learning/course/index.php?COURSE_ID=37&LESSON_ID=29266).

### macOS

Установите PostgreSQL [по официальной инструкции](https://www.postgresql.org/download/macosx/).

### Другие операционные системы

Инструкции по установке и настройке PostgreSQL для Debian, Альт СП, Альт и РОСА доступны в главе [Установка БУС/КП на другие окружения](https://dev.1c-bitrix.ru/learning/course/index.php?COURSE_ID=135&CHAPTER_ID=020866).

## Как выполнить миграцию

- Перед началом убедитесь, что срок действия вашей текущей лицензии покрывает период тестирования (до 6 месяцев) и момент финального перехода. Если лицензия истекает раньше, продлите ее до начала работ.
- Перейдите на лицензию «Энтерпрайз для Постгрес». После приобретения перехода вы получите:
  - купон для перехода на лицензию «Энтерпрайз для Постгрес». Активируйте купон после тестирования миграции,
  - ключ для тестирования миграции работающего сайта на отдельной установке продукта. Максимальный срок тестирования — 6 месяцев с момента приобретения лицензии. В течение этих 6 месяцев основной рабочий сайт продолжает работать на MySQL с вашей текущей действующей лицензией. Тестовый ключ используется только на тестовом контуре.
- Перед миграцией установите и обновите модуль *Монитор производительности* до версии 24.0.0.
- Команды в статье выполняйте из корня сайта, каталога `DOCUMENT_ROOT`. Значения `portaldb`, `bitrix`, `passwd` и `root` — образцы: подставьте свои имя базы, пользователя PostgreSQL, его пароль и пользователя MySQL.
- Проект должен использовать кодировку UTF-8. Подробнее в статье [Кодировка](../../advanced/encoding.md#conversion-wizard).
- На время миграции закройте доступ к сайту для посетителей, чтобы избежать изменений в данных в процессе копирования.

### Важно учитывать

- Вернуться на MySQL после миграции, тестирования и запуска PostgreSQL в рабочем контуре можно только вручную.
- Если на проекте используются модули из маркетплейса, [проверьте их совместимость](./compatible-code.md) с новой СУБД или обратитесь к разработчикам модуля.
- Кастомизированный проект может потребовать доработок для новой СУБД. Перед миграцией проверьте измененный код.

### Выбрать способ миграции

1. Вручную с консоли сервера.
2. С помощью мастера, встроенного в продукт.

Не все модули поддерживают PostgreSQL. Мастер миграции на первом шаге показывает установленные модули без поддержки PostgreSQL и не продолжит миграцию, пока их не удалят. Какие модули поддерживают PostgreSQL и с какой версии, смотрите в статье [Поддержка PostgreSQL в модулях](./module-support.md). Модули, которые мастер не находит, перечислены в разделе [Подготовка модулей к миграции](./module-support.md#prepare-modules).

При ручной миграции получите список из командной строки.

```bash
for mysql in `ls bitrix/modules/*/install/mysql/install.sql bitrix/modules/*/install/db/mysql/install.sql`;
do
pgsql=`echo $mysql|sed 's#/mysql/#/pgsql/#'`;
test -e $pgsql || echo $pgsql
done
```

### Порядок действий для миграции

1. Проверьте перенос на тестовом контуре:
   - сделайте [резервную копию](../../advanced/backup.md) проекта,
   - [разверните](https://dev.1c-bitrix.ru/learning/course/index.php?COURSE_ID=135&CHAPTER_ID=02014) резервную копию на тестовом контуре,
   - обновите тестовую версию проекта до последних версий продукта,
   - [проверьте кастомизированный сайт](./compatible-code.md) на совместимость доработок с СУБД PostgreSQL,
   - поменяйте лицензионный ключ на ключ для тестирования миграции, предоставленный после приобретения перехода на лицензию «Энтерпрайз для Постгрес»,
   - выполните тестовую миграцию выбранным способом,
   - проверьте проект.
2. Обновите рабочую версию проекта до последних версий продукта.
3. Активируйте купон перехода на новую версию продукта в продуктивном контуре.
4. Выполните миграцию.
5. Проверьте проект.

## Миграция через мастер {#wizard-migration}

Перейдите в административный раздел *Рабочий стол > Настройки > Настройки продукта > Список мастеров* и запустите мастер *Миграция в PostgreSQL* `bitrix:perfmon.pgsql`. Начнется пошаговый процесс миграции.

1. Сначала мастер проверяет минимальные требования. Модули, не поддерживающие PostgreSQL, нужно деинсталлировать на странице «Управление модулями» в разделе *Рабочий стол > Настройки > Настройки продукта > Модули*.

   ![](./_images/psg_1.png)

2. На втором шаге выберите уже созданную базу или создайте новую базу с помощью мастера. Укажите логин и пароль администратора, чтобы создать пользователя и базу данных.

   ![](./_images/psg_2.png)

3. Задайте имя пользователя, пароль и базу данных для миграции.

   ![](./_images/psg_3.png)

   Если возникнет ошибка, система ее отобразит. Исправьте ошибку и нажмите «Далее».

   ![](./_images/psg_4.png)

4. После создания базы данных и проверки подключения добавьте подключение в файл [`/bitrix/.settings.php`](../../framework/settings.md). Откройте ссылку в окне мастера, чтобы отредактировать файл в новой вкладке. В файле должен появиться блок подключения.

   Перед правкой проверьте, нет ли на проекте `/local/.settings.php`: ядро читает только один файл конфигурации, и файл в `/local/` имеет приоритет. Если он есть, правьте его, иначе блок подключения из `/bitrix/.settings.php` останется незамеченным. Как устроены два файла, читайте в разделе [Конфигурация в папке /local/](../../framework/settings.md#local-folder).

   ![](./_images/psg_5.png)

   Параметры подключения: `className` — класс соединения, `host`, `database`, `login`, `password` — адрес, имя базы и учетные данные, `options` — флаги клиента, `charset` — кодировка подключения, `include_after_connected` — файл, который подключается после соединения. Для PostgreSQL укажите `'charset' => 'utf8'`. Ключ `readonly` оставьте в секции `connections`, если он был в конфигурации. Полное описание секции — в статье [Настройки](../../framework/settings.md).

   ```php
   'connections' => [
       'value' => [
           'default' => [
               'className' => '\\Bitrix\\Main\\DB\\MysqliConnection',
               'host' => 'localhost',
               'database' => 'cp',
               'login' => 'cp',
               'password' => 'cp',
               'options' => 2,
               'charset' => 'utf8',
               'include_after_connected' => '',
           ],
           'default_pgsql' => [
               'className' => '\\Bitrix\\Main\\DB\\PgsqlConnection',
               'host' => 'localhost',
               'database' => 'portal',
               'login' => 'bitrix',
               'password' => 'passwd',
               'options' => 2,
               'charset' => 'utf8',
               'include_after_connected' => '',
           ],
       ],
       'readonly' => true,
   ]
   ```
5. На следующем шаге мастера выберите добавленное подключение.

   ![](./_images/psg_6.png)

   На время копирования таблиц из MySQL сайт будет закрыт от посетителей. Данные не должны изменяться во время копирования, иначе целостность базы данных может быть нарушена. При миграции через мастер закрывать сайт вручную не нужно: мастер делает это сам. Вручную доступ закрывают только при миграции через командную строку.

   ![](./_images/psg_7.png)

   После этого начнется процесс копирования данных.

   ![](./_images/psg_8.png)

6. Дождитесь сообщения об окончании копирования. Время выполнения процесса зависит от объема данных, мощности сервера и настроек базы данных.

   ![](./_images/psg_9.png)

7. Отредактируйте `.settings.php`, который читает ядро — `/local/.settings.php`, если он есть, иначе `/bitrix/.settings.php`: переименуйте подключения в разделе `connections`.
   - `default` в `default_mysql`.
   - `default_pgsql` в `default`.

Миграция через мастер завершена.

![](./_images/psg_10.png)

{% note info "" %}

Сайт для доступа откроется автоматически после завершения миграции.

{% endnote %}

## Миграция через командную строку {#cli-migration}

1. Создайте пользователя и базу PostgreSQL.

   ```bash prompt="$"
   $ sudo -u postgres createuser bitrix
   $ sudo -u postgres psql -c 'grant create on schema public to "bitrix"'
   GRANT
   $ sudo -u postgres createdb portaldb --owner bitrix --lc-ctype C.UTF-8 --template=template0
   $ sudo -u postgres psql -d portaldb -c 'CREATE EXTENSION IF NOT EXISTS pgcrypto'
   CREATE EXTENSION
   $ sudo -u postgres psql -d portaldb -c 'ALTER USER "bitrix" WITH PASSWORD '\''passwd'\'''
   ALTER ROLE
   ```
2. Остановите cron и веб-сервер, чтобы данные не изменялись во время переноса.

   ```bash prompt="$"
   $ systemctl stop cron
   $ systemctl stop apache2
   $ systemctl stop php-fpm
   $ systemctl stop nginx
   ```
3. Создайте каталог для дампов с доступом только для своего пользователя и сделайте дамп базы данных MySQL.

   В дампе лежат данные пользователей, хеши паролей и содержимое всех таблиц. Не оставляйте его в общем каталоге вроде `/tmp`: файл должен быть доступен только тому пользователю, от которого выполняется миграция. Каталог и права подберите по политике хостинга, ниже — образец.

   ```bash prompt="$"
   $ install -d -m 700 ~/pgsql-migration
   $ mysqldump --opt --skip-extended-insert --hex-blob -u root portaldb > ~/pgsql-migration/mysql_dump.sql
   $ chmod 600 ~/pgsql-migration/mysql_dump.sql
   ```
4. Сконвертируйте его в PostgreSQL.

   ```bash prompt="$"
   $ php -f bitrix/modules/perfmon/tools/mysql_to_pgsql.php -- --mysqldump="$HOME/pgsql-migration/mysql_dump.sql" > ~/pgsql-migration/pgsql_dump.sql
   $ chmod 600 ~/pgsql-migration/pgsql_dump.sql
   ```
5. Убедитесь, что все получилось.

   ```bash prompt="$"
   $ less ~/pgsql-migration/pgsql_dump.sql
   ```
6. Добавьте дамп в PostgreSQL.

   ```bash prompt="$"
   $ psql -b -q --host localhost --username bitrix -d portaldb -f ~/pgsql-migration/pgsql_dump.sql
   ```

   Команда запросит пароль пользователя `bitrix`, который вы задали на первом шаге. Не убирайте параметр `--host localhost`. Без него `psql` подключается через локальный сокет, и при проверке `peer` в файле `pg_hba.conf` сервер вернет ошибку `Peer authentication failed`, если имя системного пользователя не совпадает с именем пользователя PostgreSQL.

   Если импорт завершился с ошибками, устраните причину и повторите команду. Дамп удаляет таблицы, которые уже созданы в базе PostgreSQL, и создает их заново.
7. Добавьте дополнительные функции в PostgreSQL.

   ```bash prompt="$"
   $ grep -v 'ALTER TABLE b_group' bitrix/modules/main/install/pgsql/install_add.sql | psql -b -q --host localhost --username bitrix -d portaldb
   ```

   Строку `ALTER TABLE b_group ALTER COLUMN id RESTART WITH 10` из файла `install_add.sql` команда исключает: она сбрасывает счетчик групп на значение по умолчанию, а в перенесенной базе счетчик уже соответствует данным из дампа. Фильтр можно убрать только на чистой установке, где групп еще нет.
8. Отредактируйте файл [.settings.php](../../framework/settings.md), который читает ядро.

   ```bash prompt="$"
   $ vi bitrix/.settings.php
   ```

   Если на проекте есть `/local/.settings.php`, ядро читает только его: правьте этот файл, иначе подключение к PostgreSQL останется незамеченным и сайт продолжит работать со старой базой. Порядок чтения описан в разделе [Конфигурация в папке /local/](../../framework/settings.md#local-folder).

   В секции `connections` укажите подключение к PostgreSQL:

   ```php
   'connections' => [
       'value' => [
           'default' => [
               'className' => '\\Bitrix\\Main\\DB\\PgsqlConnection',
               'host' => 'localhost',
               'database' => 'portaldb',
               'login' => 'bitrix',
               'password' => 'passwd',
               'options' => 2,
               'charset' => 'utf8',
               'include_after_connected' => '',
           ],
       ],
   ],
   ```
9. Удалите из базы записи о модулях без поддержки PostgreSQL. Команда ниже проходит по модулям, у которых нет каталога `install/pgsql`, и удаляет их строки из `b_module`. Таблицы самих модулей при этом остаются в базе: деинсталляция в продукте до миграции удаляет и данные, а этот шаг — только отметку об установке, поэтому в интерфейсе модуль исчезает, но его таблицы сохраняются.

   ```bash prompt="$"
   $ for mysql in `ls bitrix/modules/*/install/mysql/install.sql bitrix/modules/*/install/db/mysql/install.sql`;
   do
   pgsql=`echo $mysql|sed 's#/mysql/#/pgsql/#'`;
   test -e $pgsql || sudo -u postgres psql -d portaldb -a -c "delete from b_module where id='`echo $pgsql|cut -d '/' -f 3`'";
   done

   delete from b_module where id='abtest'
   DELETE 0
   delete from b_module where id='advertising'
   DELETE 0
   delete from b_module where id='b24connector'
   DELETE 0
   delete from b_module where id='biconnector'
   DELETE 0
   ........
   ```
10. Запустите сервисы.

    ```bash prompt="$"
    $ systemctl start cron
    $ systemctl start apache2
    $ systemctl start php-fpm
    $ systemctl start nginx
    ```

11. Проверьте миграцию: откройте публичную страницу и административный раздел, проверьте список элементов инфоблока и список пользователей.

12. После проверки удалите дампы — они содержат данные пользователей.

    ```bash prompt="$"
    $ rm -f ~/pgsql-migration/mysql_dump.sql ~/pgsql-migration/pgsql_dump.sql
    ```
