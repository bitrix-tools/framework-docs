---
title: Задать признак HttpOnly Cookie::setHttpOnly
description: Метод Cookie::setHttpOnly записывает признак HttpOnly. С ним браузер не отдает cookie скриптам страницы.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Cookie::setHttpOnly` записывает признак `HttpOnly`. С этим признаком браузер не отдает cookie скриптам страницы.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Cookie`:

```php
public function setHttpOnly(bool $httpOnly): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| httpOnly\* | `bool` | `true` — браузер не отдает cookie скриптам страницы, `false` — отдает |

## Возвращаемое значение

Метод возвращает текущий объект `Bitrix\Main\Web\Http\Cookie`.

## Особенности

- Признак включен по умолчанию: свойство объекта объявлено со значением `true`. Метод нужен, чтобы его выключить.

## Примеры

**Пример.** Код выключает признак и выводит значение:

```php
<?php
use Bitrix\Main\Web\Http\Cookie;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cookie = new Cookie('demo_city', 'Москва');
var_dump($cookie->getHttpOnly());

$cookie->setHttpOnly(false);
var_dump($cookie->getHttpOnly());
```

Код выведет:

```text
bool(true)
bool(false)
```

## Смотрите также

- [Cookie::getHttpOnly](get-http-only.md)
