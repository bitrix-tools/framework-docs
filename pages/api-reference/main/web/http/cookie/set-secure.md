---
title: Задать признак Secure Cookie::setSecure
description: Метод Cookie::setSecure записывает признак Secure. С ним браузер отправляет cookie только по HTTPS.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Cookie::setSecure` записывает признак `Secure`. С этим признаком браузер отправляет cookie только по защищенному протоколу HTTPS.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Cookie`:

```php
public function setSecure(bool $secure): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| secure\* | `bool` | `true` — отправлять cookie только по HTTPS, `false` — по любому протоколу |

## Возвращаемое значение

Метод возвращает текущий объект `Bitrix\Main\Web\Http\Cookie`.

## Особенности

- Признак выключен по умолчанию: свойство объекта объявлено со значением `false`.
- Метод только записывает значение. Заголовок `Set-Cookie` формирует код, который отправляет cookie.

## Примеры

**Пример.** Код включает признак и выводит значение:

```php
<?php
use Bitrix\Main\Web\Http\Cookie;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cookie = new Cookie('demo_city', 'Москва');
$cookie->setSecure(true);

var_dump($cookie->getSecure());
```

Код выведет `bool(true)`.

## Смотрите также

- [Cookie::getSecure](get-secure.md)
