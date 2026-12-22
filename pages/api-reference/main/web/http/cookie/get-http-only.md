---
title: Получить признак HttpOnly Cookie::getHttpOnly
description: Метод Cookie::getHttpOnly возвращает признак HttpOnly. По умолчанию он включен.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Cookie::getHttpOnly` возвращает признак `HttpOnly`, который задал [setHttpOnly](set-http-only.md).

Сигнатура метода в классе `Bitrix\Main\Web\Http\Cookie`:

```php
public function getHttpOnly(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если браузер не отдает cookie скриптам страницы, и `false`, если отдает.

## Особенности

- У новой cookie признак включен: свойство объекта объявлено со значением `true`.

## Примеры

**Пример.** Код выводит признак у новой cookie:

```php
<?php
use Bitrix\Main\Web\Http\Cookie;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cookie = new Cookie('demo_city', 'Москва');

var_dump($cookie->getHttpOnly());
```

Код выведет `bool(true)`.

## Смотрите также

- [Cookie::setHttpOnly](set-http-only.md)
