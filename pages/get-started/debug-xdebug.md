---
title: Отладка кода с помощью Xdebug
description: Настройка Xdebug в Docker-окружении и BitrixVM, подключение PhpStorm и VS Code, запуск отладки страниц, AJAX-экшенов, агентов и cron-скриптов в Bitrix Framework.
---

Xdebug — расширение PHP для пошаговой отладки. Оно позволяет остановить выполнение скрипта в нужной строке и посмотреть значения переменных в IDE без вызовов `echo` и `var_dump`.

Расширение Xdebug входит в состав официального [Docker-окружения](install-env.md#docker-images) и виртуальной машины BitrixVM. Для отладки выполните три действия:

1. Включите расширение в [Docker-окружении](#docker) или в [BitrixVM](#bitrixvm).

2. [Настройте IDE](#ide): прием соединений и сопоставление путей.

3. [Запустите отладку](#start-debugging): передайте триггер в запросе или в переменной окружения.

{% note tip "" %}

Параметры, режимы работы и способы запуска отладки описаны в [документации Xdebug](https://xdebug.org/docs/).

{% endnote %}

{% note warning "" %}

Не оставляйте Xdebug включенным на сервере с рабочим сайтом. Расширение может снижать производительность PHP, даже когда отладка не запущена.

{% endnote %}

## Включить Xdebug в Docker-окружении {#docker}

Расширение `xdebug` уже входит в состав образа `bitrix24/php`, но по умолчанию отключено.

Чтобы не менять файлы репозитория `env-docker`, задайте настройки в отдельном файле и подключите его к контейнеру `php` как том `volume`. Все команды выполняйте в папке `env-docker` — той, где лежит `docker-compose.yml`.

1. Создайте в папке `env-docker` файл `xdebug.ini`.

   ```ini
   zend_extension=xdebug.so

   xdebug.mode=debug
   xdebug.start_with_request=trigger
   xdebug.client_host=host.docker.internal
   xdebug.client_port=9003
   xdebug.idekey=PHPSTORM
   ```

   - `xdebug.start_with_request=trigger` — Xdebug подключается к IDE, только если в запросе есть [триггер](#start-debugging).

   - `xdebug.client_host` и `xdebug.client_port` — адрес компьютера с IDE и порт, который слушает IDE.

   - `xdebug.idekey` — ключ, который Xdebug передает в IDE. Он важен только при работе через DBGp-прокси.

2. Создайте в той же папке файл `docker-compose.override.yml`. Docker Compose применит его вместе с `docker-compose.yml`.

   ```yaml
   services:
     php:
       volumes:
         - ./xdebug.ini:/usr/local/etc/php/conf.d/zz-xdebug.ini:ro
       extra_hosts:
         - "host.docker.internal:host-gateway"
   ```

   Путь `./xdebug.ini` отсчитывается от папки `env-docker`. Если файла там нет, Docker создаст вместо него пустую папку `xdebug.ini`, и контейнер `php` не запустится. В этом случае удалите папку и создайте файл.

3. Примените настройки. Docker Compose пересоздаст контейнер `php`.

   ```bash
   docker compose up -d
   ```

   Если позже измените `xdebug.ini`, перезапустите контейнер командой `docker compose restart php`.

4. Проверьте, что расширение подключилось.

   ```bash
   docker compose exec php php -v
   ```

   В выводе должна появиться строка с Xdebug.

5. [Настройте IDE](#ide). Папка сайта в контейнере — `/opt/www`.

Чтобы отключить Xdebug, укажите в `xdebug.ini` значение `xdebug.mode=off` и выполните `docker compose restart php`.

{% note info "" %}

Директива `extra_hosts` нужна в Linux, где имя `host.docker.internal` не определяется автоматически. В macOS и Windows эту строку можно не указывать.

{% endnote %}

## Включить Xdebug в BitrixVM {#bitrixvm}

В виртуальной машине расширение уже установлено, но отключено. Его настройки лежат в файле `/etc/php.d/15-xdebug.ini.disabled`, а рядом находится пустой файл `15-xdebug.ini`.

1. Подключитесь к машине по SSH под пользователем `root`.

2. Проверьте имена файлов. Если файла с Xdebug нет, расширение не установлено.

   ```bash
   ls -l /etc/php.d/ | grep xdebug
   ```

3. Замените пустой файл файлом с настройками. Если команда спросит о замене, подтвердите ее.

   ```bash
   mv /etc/php.d/15-xdebug.ini.disabled /etc/php.d/15-xdebug.ini
   ```

4. Приведите файл к виду, где `xdebug.client_host` — IP-адрес компьютера с IDE в той же сети, что и виртуальная машина.

   ```ini
   zend_extension=xdebug.so

   xdebug.mode=debug
   xdebug.start_with_request=trigger
   xdebug.client_host=192.168.1.10
   xdebug.client_port=9003
   xdebug.idekey=PHPSTORM
   ```

5. Перезапустите Apache. В BitrixVM PHP работает как модуль этого веб-сервера.

   ```bash
   systemctl restart httpd
   ```

6. Проверьте, что расширение подключилось. В выводе должна появиться строка с Xdebug.

   ```bash
   php -v
   ```

7. [Настройте IDE](#ide). Папка сайта на виртуальной машине — `/home/bitrix/www`.

Чтобы отключить Xdebug, верните файлы в исходное состояние и перезапустите Apache:

```bash
mv /etc/php.d/15-xdebug.ini /etc/php.d/15-xdebug.ini.disabled
touch /etc/php.d/15-xdebug.ini
systemctl restart httpd
```

## Настроить IDE {#ide}

Соединение открывает Xdebug, а IDE его принимает. Поэтому IDE должна слушать порт из параметра `xdebug.client_port` — `9003`, а брандмауэр компьютера должен разрешать входящие соединения на этот порт.

Откройте в IDE локальную копию файлов сайта. Она должна совпадать с файлами на сервере, иначе точки останова попадут не на те строки. В Docker-окружении файлы сайта лежат в [томе Docker](install-env.md#docker-images), а не в папке `env-docker`. Скопировать их на компьютер можно командой:

```bash
docker compose cp php:/opt/www ./www
```

Из BitrixVM скопируйте папку `/home/bitrix/www` по SFTP или командой `scp`. В IDE откройте как проект саму папку сайта, в примере — `www`.

Затем сопоставьте корень локальной копии с папкой сайта на сервере: `/opt/www` в Docker-окружении или `/home/bitrix/www` в BitrixVM.

### PhpStorm

1. В настройках *PHP > Debug* проверьте, что в поле *Debug port* раздела *Xdebug* есть порт `9003`.

2. В настройках *PHP > Servers* добавьте сервер.

   - *Name* — имя сервера, например `bitrix`. Оно понадобится для отладки [CLI-скриптов](#cli).

   - *Host* и *Port* — адрес и порт, по которым сайт открывается в браузере. Для Docker-окружения порт HTTP по умолчанию — `8588`.

   - *Debugger* — `Xdebug`.

   - *Use path mappings* — включите и укажите для корня проекта путь к папке сайта на сервере.

3. Включите прием соединений отладчика кнопкой на панели инструментов или в меню *Run*.

Если PhpStorm не найдет подходящий сервер, при первом соединении он покажет окно, в котором можно выбрать сопоставление путей.

### VS Code

Установите расширение [PHP Debug](https://marketplace.visualstudio.com/items?itemName=xdebug.php-debug) и создайте в проекте файл `.vscode/launch.json`. Для BitrixVM замените `/opt/www` на `/home/bitrix/www`.

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Listen for Xdebug",
            "type": "php",
            "request": "launch",
            "port": 9003,
            "pathMappings": {
                "/opt/www": "${workspaceFolder}"
            }
        }
    ]
}
```

Запустите конфигурацию *Listen for Xdebug* на панели *Run and Debug*. Имя сервера для VS Code не нужно.

## Запустить отладку {#start-debugging}

В режиме `xdebug.start_with_request=trigger` отладка начинается, только если Xdebug находит триггер. Поставьте в IDE точку останова, включите прием соединений и передайте триггер одним из способов.

| Что отлаживать | Как передать триггер |
|---|---|
| Один запрос страницы | GET-параметр `XDEBUG_TRIGGER=1` |
| Страница и все следующие запросы, включая AJAX | GET-параметр `XDEBUG_SESSION_START=PHPSTORM` или расширение для браузера. Оба способа устанавливают cookie `XDEBUG_SESSION` |
| CLI-скрипт | Переменная окружения `XDEBUG_SESSION=1` |

Например, чтобы отладить главную страницу, откройте адрес сайта с параметром:

```text
http://10.0.1.119:8588/?XDEBUG_TRIGGER=1
```

Замените `10.0.1.119:8588` на адрес своего сайта.

Значение триггера может быть любым: Xdebug проверяет его, только если задан параметр `xdebug.trigger_value`.

Cookie `XDEBUG_SESSION` действует, пока вы не закроете браузер. Чтобы завершить отладку раньше, откройте страницу с параметром `XDEBUG_SESSION_STOP=1`: Xdebug удалит cookie.

Расширения для браузера перечислены в разделе [Browser Extension Initiation](https://xdebug.org/docs/step_debug#browser-extensions) документации Xdebug.

Если точка останова не срабатывает, проверьте соединение с IDE из командной строки. В Docker-окружении выполните:

```bash
docker compose exec -e XDEBUG_SESSION=1 php php -r 'echo "ok\n";'
```

В BitrixVM выполните `XDEBUG_SESSION=1 php -r 'echo "ok\n";'`. Если соединение установлено, команда выведет только `ok`. Если IDE недоступна, Xdebug выведет сообщение `Could not connect to debugging client` с адресом и портом, к которым пытался подключиться.

## Особенности отладки Bitrix Framework

В Bitrix Framework код может не выполниться из-за кеша или выполниться в другом запросе. От этого зависит, как запускать отладку.

### Кеширование

Если точка останова в компоненте не срабатывает, проверьте кеширование. Страница может загружаться из кеша без выполнения кода компонента.

- Отключите [композитный сайт](../performance/composite-site.md) на время отладки. Он отдает страницу из готового HTML-кеша, не доходя до PHP-кода компонента.

- Передайте в вызов компонента параметр `CACHE_TYPE` со значением `N` или [сбросьте кеш](../performance/caching.md#kak-obnovit-kesh-vruchnuyu) кнопкой на панели инструментов. При `N` метод `startResultCache()` не читает кеш, и код компонента выполняется на каждом хите. Другие значения описаны в разделе [Кеширование компонентов](../framework/components.md#component-caching).

- Проверьте [кеш меню](../cms-basics/menu.md#menu-cache), кеш инфоблоков и [управляемый кеш](../performance/caching.md#managed-cache). Они также могут возвращать готовый результат без выполнения кода компонента.

### AJAX-экшены

Запросы к [контроллерам](../framework/controllers.md#http-ajax) поступают на `/bitrix/services/main/ajax.php`. Это отдельные запросы, поэтому параметр `XDEBUG_TRIGGER` из адреса страницы на них не действует.

Используйте cookie `XDEBUG_SESSION`. Откройте страницу с параметром `XDEBUG_SESSION_START=PHPSTORM` или включите отладку в расширении для браузера, затем выполните действие, которое отправляет AJAX-запрос. Браузер автоматически отправит cookie вместе с запросом на тот же домен.

### Агенты и cron-скрипты {#cli}

Агенты, которые система запускает на хитах, отлаживайте как обычный запрос к сайту. Они выполняются после отправки ответа, поэтому точка останова может сработать, когда страница уже загрузилась.

Стандартный скрипт для cron `/bitrix/modules/main/tools/cron_events.php` выполняет только непериодические агенты. Периодические отлаживайте на хите. Агент запустится, только если наступил срок его запуска. Подробнее о типах агентов и режимах — в разделе [Запустить агента](../framework/background-jobs.md#run-agent).

Агенты, которые запускает cron, выполняются в CLI. В этом режиме нет cookie и GET-параметров, поэтому передайте триггер через переменную окружения `XDEBUG_SESSION`. Переменная `PHP_IDE_CONFIG` нужна только для PhpStorm: она указывает имя сервера из настроек *PHP > Servers*, по которому IDE находит сопоставление путей.

В Docker-окружении выполните команду в папке `env-docker`:

```bash
docker compose exec --user=bitrix \
  -e XDEBUG_SESSION=1 -e PHP_IDE_CONFIG="serverName=bitrix" php \
  php -f /opt/www/bitrix/modules/main/tools/cron_events.php
```

В BitrixVM выполните команду под пользователем `root`:

```bash
su - bitrix -c 'XDEBUG_SESSION=1 PHP_IDE_CONFIG="serverName=bitrix" php -f /home/bitrix/www/bitrix/modules/main/tools/cron_events.php'
```

Если вы полностью перевели агенты на cron, вместо стандартного скрипта укажите путь к своему скрипту `/bitrix/php_interface/cron_events.php`: стандартный скрипт не запускает агенты, когда настройка `check_agents` равна `N`.

{% note warning "" %}

Скрипт выполняет не только нужный агент, но и другие агенты, у которых наступил срок запуска, а также рассылки, почтовые события и резервное копирование по расписанию. Отлаживайте его на копии сайта, а не на рабочем проекте.

{% endnote %}

В Docker-окружении стандартный скрипт раз в минуту запускает отдельный контейнер `cron`. Xdebug в нем не включен, и он может выполнить агент раньше вас. Остановите контейнер на время отладки командой `docker compose stop cron`, а затем запустите снова командой `docker compose start cron`.

### Долгие операции

Во время пошаговой отладки скрипт останавливается в заданной точке, а веб-сервер ожидает ответа. Если PHP ничего не передает дольше таймаута, Nginx закрывает соединение и возвращает ошибку 504. Увеличьте таймаут в конфигурации Nginx.

- В Docker-окружении таймаут по умолчанию — 60 секунд. Добавьте директиву `fastcgi_read_timeout 3600s;` в блоки `server` файла `confs/nginx/conf.d/default.conf`, затем выполните `docker compose restart nginx`.

- В BitrixVM таймаут — 300 секунд. Измените значение `proxy_read_timeout` в файле `/etc/nginx/nginx.conf`, например на `3600`. Затем под пользователем `root` проверьте синтаксис и примените настройки:

  ```bash
  nginx -t && nginx -s reload
  ```

Параметр `max_execution_time` в PHP менять не нужно. В Linux он ограничивает процессорное время, а ожидание команды от IDE в него не входит.
