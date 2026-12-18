---
title: Получить адрес для заголовка письма Address::getEncoded
description: Метод Address::getEncoded возвращает адрес с именем в кодировке заголовка письма или адрес без имени в угловых скобках.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Address::getEncoded` собирает адрес для заголовка письма. Имя метод кодирует в base64 по правилам заголовков, адрес заключает в угловые скобки.

Сигнатура метода в классе `Bitrix\Main\Mail\Address`:

```php
public function getEncoded()
```

## Возвращаемое значение

Метод возвращает строку вида `=?<кодировка>?B?<base64>?= <email>`, если у объекта есть имя. Без имени метод возвращает строку `<email>`. Если адрес не сохранен, метод возвращает `null`.

Кодировку метод берет из константы `SITE_CHARSET`.

## Особенности

Метод кодирует имя одним блоком, а не по словам. Значение имени метод берет из свойства объекта, без вызова [getName](get-name.md), поэтому служебная запись эмодзи попадает в заголовок как есть.

## Примеры

**Пример.** Код собирает адрес с именем и адрес без имени:

```php
<?php
use Bitrix\Main\Mail\Address;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$address = (new Address())->setName('Отдел продаж')->setEmail('sales@example.ru');
echo $address->getEncoded() . PHP_EOL;

$emailOnlyAddress = (new Address())->setEmail('sales@example.ru');
echo $emailOnlyAddress->getEncoded();
```

Код выведет строку с именем в base64 и адрес в угловых скобках. Значение base64 зависит от кодировки установки.

**Например:**

```text
=?UTF-8?B?0J7RgtC00LXQuyDQv9GA0L7QtNCw0LY=?= <sales@example.ru>
<sales@example.ru>
```

## Смотрите также

- [Address::get](get.md)
- [Address::getName](get-name.md)
