---
title: Получить запрошенную страницу Request::getRequestedPage
description: Метод Request::getRequestedPage возвращает путь к запрошенной странице, вычисленный из SCRIPT_NAME.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Request::getRequestedPage` возвращает путь к запрошенной странице, например `/catalog/index.php`. Метод вычисляет путь из значения [getScriptName](get-script-name.md).

Сигнатура метода в классе `Bitrix\Main\Request`:

```php
public function getRequestedPage()
```

## Возвращаемое значение

Метод возвращает путь к странице от корня сайта. Если ключа `SCRIPT_NAME` нет, метод возвращает `null`. Если значение пустое, метод возвращает его без изменений, например пустую строку.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\IO\InvalidPathException` | Значение `SCRIPT_NAME` содержит нулевой байт или `..` поднимается выше начала пути |

## Особенности

- Метод приводит путь к единому виду через `Path::normalize`. Нормализация заменяет повторяющиеся косые черты одной, убирает сегменты `.` и `..` и удаляет косую черту в конце. Если путь не начинается с `/` и не начинается с буквы диска, например `C:/`, метод добавляет `/` в начало.
- Метод запоминает результат в объекте запроса. Повторный вызов возвращает сохраненное значение. Если результат — `null`, метод его не запоминает. У `HttpRequest` метод `addFilter` сбрасывает сохраненное значение.
- Класс [HttpRequest](../http-request/index.md) переопределяет метод и вычисляет страницу из адреса запроса `REQUEST_URI`. Из `SCRIPT_NAME` он вычисляет страницу, только если `REQUEST_URI` пустой, например при запуске из консоли.

## Примеры

**Пример 1.** Код выводит путь к запрошенной странице текущего запроса:

```php
<?php
use Bitrix\Main\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = Context::getCurrent()->getRequest();

echo $request->getRequestedPage();
```

Для адреса `/catalog/index.php?unit=kg` код выведет `/catalog/index.php`. При запуске из консоли код выведет путь к скрипту с `/` в начале.

**Пример 2.** Код создает запрос с данными сервера без `REQUEST_URI`, поэтому метод вычисляет страницу из `SCRIPT_NAME`:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$server = new Server(['SCRIPT_NAME' => 'catalog//units/./index.php']);
$request = new HttpRequest($server, [], [], [], []);

echo $request->getRequestedPage();
```

Код выведет `/catalog/units/index.php`.

## Смотрите также

- [Request::getRequestedPageDirectory](get-requested-page-directory.md)
- [Request::getScriptName](get-script-name.md)
