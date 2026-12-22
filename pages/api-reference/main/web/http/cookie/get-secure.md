---
title: Получить признак Secure Cookie::getSecure
description: Метод Cookie::getSecure возвращает признак Secure. По умолчанию он выключен.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Cookie::getSecure` возвращает признак `Secure`, который задал [setSecure](set-secure.md).

Сигнатура метода в классе `Bitrix\Main\Web\Http\Cookie`:

```php
public function getSecure(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если cookie отправляется только по HTTPS, и `false`, если по любому протоколу.

## Особенности

- У новой cookie признак выключен: свойство объекта объявлено со значением `false`.

## Примеры

**Пример.** Код выводит признак у новой cookie:

```php
<?php
use Bitrix\Main\Web\Http\Cookie;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cookie = new Cookie('demo_city', 'Москва');

var_dump($cookie->getSecure());
```

Код выведет `bool(false)`.

## Смотрите также

- [Cookie::setSecure](set-secure.md)
