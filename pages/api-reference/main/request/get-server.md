---
title: Получить данные сервера Request::getServer
description: Метод Request::getServer возвращает объект Server с данными сервера, которые передали в запрос при создании.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Request::getServer` возвращает объект `Bitrix\Main\Server`, который передали в конструктор запроса. Для текущего запроса это тот же объект, что возвращает [Context::getServer](../context/get-server.md).

Сигнатура метода в классе `Bitrix\Main\Request`:

```php
public function getServer()
```

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\Server](../server/index.md). Метод `get` объекта возвращает значение из данных сервера по ключу, например `get('HTTP_USER_AGENT')`.

## Примеры

**Пример.** Код выводит корневой каталог сайта из данных сервера текущего запроса:

```php
<?php
use Bitrix\Main\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = Context::getCurrent()->getRequest();

echo $request->getServer()->getDocumentRoot();
```

Код выведет путь к корню сайта, например `/opt/www`.

## Смотрите также

- [Context::getServer](../context/get-server.md)
- [Request::getScriptName](get-script-name.md)
