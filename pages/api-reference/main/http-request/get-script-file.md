---
title: Получить файл скрипта HttpRequest::getScriptFile
description: Метод HttpRequest::getScriptFile возвращает путь к файлу скрипта и учитывает правила urlrewrite.php и routing_index.php.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 14.9.2

{% endnote %}

Метод `HttpRequest::getScriptFile` возвращает путь к файлу, который выполняет запрос. Если адрес обработало правило `urlrewrite.php`, метод возвращает файл из правила, а не служебный скрипт.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function getScriptFile()
```

## Возвращаемое значение

Метод возвращает путь от корня сайта, например `/catalog/index.php`. Метод берет путь из [Request::getScriptName](../request/get-script-name.md), то есть из переменной сервера `SCRIPT_NAME`.

Если `SCRIPT_NAME` равна `/bitrix/routing_index.php`, `/bitrix/urlrewrite.php` или `/404.php`, а переменная сервера `REAL_FILE_PATH` не пустая, метод возвращает `REAL_FILE_PATH`. Переменную `REAL_FILE_PATH` задает `urlrewrite.php`, когда находит правило для адреса.

Если переменной `SCRIPT_NAME` нет, метод возвращает `null`.

## Примеры

**Пример.** Код создает запрос, который обработало правило `urlrewrite.php`, и получает файл скрипта:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new HttpRequest(
    new Server([
        'SCRIPT_NAME' => '/bitrix/urlrewrite.php',
        'REAL_FILE_PATH' => '/catalog/index.php',
        'REQUEST_URI' => '/catalog/units/kg/',
    ]),
    [],
    [],
    [],
    []
);

echo $request->getScriptName() . ' ' . $request->getScriptFile();
```

Код выведет `/bitrix/urlrewrite.php /catalog/index.php`.

## Смотрите также

- [HttpRequest::getRequestUri](get-request-uri.md)
- [Request::getRequestedPage](../request/get-requested-page.md)
