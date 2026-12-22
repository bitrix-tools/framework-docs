---
title: Создать cookie Cookie::__construct
description: Конструктор Cookie::__construct записывает имя, значение и срок действия cookie. Остальные параметры получают значения по умолчанию.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Cookie::__construct` создает cookie с именем, значением и сроком действия. Домен, путь и флаги конструктор не принимает, их задают сеттерами.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Cookie`:

```php
public function __construct(string $name, ?string $value, int $expires = 0)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Имя cookie |
| value\* | `string` \| `null` | Значение cookie. Допускается `null` |
| expires | `int` | Срок действия — метка времени Unix. По умолчанию — `0` |

## Возвращаемое значение

Конструктор не возвращает значение.

## Особенности

- Конструктор только записывает переданные значения и не проверяет их. Имя с пробелами или точкой с запятой сохраняется как есть.
- Остальные параметры получают значения по умолчанию: `HttpOnly` — `true`, путь — `/`, `Secure` — `false`, домен и `SameSite` — не заданы.
- Срок `0` означает cookie на сеанс браузера, так значение передается в функцию `setcookie`.
- Метод не создает cookie на сайте и не отправляет ее. Объект хранится в памяти, пока его не передадут HTTP-клиенту или коллекции [HttpCookies](../../http-cookies/index.md).

## Примеры

**Пример.** Код создает cookie и выводит его имя, значение и срок:

```php
<?php
use Bitrix\Main\Web\Http\Cookie;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cookie = new Cookie('demo_city', 'Москва');

echo $cookie->getName() . '=' . $cookie->getValue() . PHP_EOL;
echo $cookie->getExpires();
```

Код выведет:

```text
demo_city=Москва
0
```

## Смотрите также

- [Cookie::getName](get-name.md)
- [HttpCookies](../../http-cookies/index.md)
