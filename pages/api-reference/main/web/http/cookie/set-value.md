---
title: Задать значение cookie Cookie::setValue
description: Метод Cookie::setValue записывает значение cookie. Допускает null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Cookie::setValue` записывает значение cookie. Возвращает текущий объект, поэтому вызов можно объединять в цепочку с другими сеттерами.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Cookie`:

```php
public function setValue(?string $value): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` \| `null` | Значение cookie. `null` допустим |

## Возвращаемое значение

Метод возвращает текущий объект `Bitrix\Main\Web\Http\Cookie`.

## Особенности

- Метод не кодирует значение. Кодирование выполняют те, кто отправляет cookie: коллекция [HttpCookies](../../http-cookies/index.md) в методе `implode` и код, который формирует заголовок ответа.
- Метод не проверяет длину значения и не шифрует его. Значение шифрует [CookiesCrypter](../../cookies-crypter/index.md), когда cookie имеет тип `CryptoCookie`.

## Примеры

**Пример.** Код меняет значение cookie:

```php
<?php
use Bitrix\Main\Web\Http\Cookie;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cookie = new Cookie('demo_city', 'Москва');
$cookie->setValue('Казань');

echo $cookie->getValue();
```

Код выведет `Казань`.

## Смотрите также

- [Cookie::getValue](get-value.md)
