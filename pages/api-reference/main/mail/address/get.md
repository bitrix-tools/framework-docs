---
title: Получить адрес строкой Address::get
description: Метод Address::get возвращает адрес строкой «Имя <email>» или «<email>». Без адреса метод возвращает null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Address::get` собирает адрес строкой в том виде, в каком его читает человек. Для заголовка письма адрес собирает метод [getEncoded](get-encoded.md).

Сигнатура метода в классе `Bitrix\Main\Mail\Address`:

```php
public function get()
```

## Возвращаемое значение

Метод возвращает строку `Имя <email>`, если у объекта есть имя. Без имени метод возвращает строку `<email>`. Если адрес не сохранен, метод возвращает `null`.

## Особенности

Адрес метод всегда заключает в угловые скобки. Значение имени берется из свойства объекта, без вызова [getName](get-name.md), поэтому служебная запись эмодзи не декодируется.

## Примеры

**Пример.** Код выводит адрес с именем, адрес без имени и пустой объект:

```php
<?php
use Bitrix\Main\Mail\Address;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$address = new Address('Отдел продаж <sales@example.ru>');
echo $address->get() . PHP_EOL;

$emailOnlyAddress = new Address('sales@example.ru');
echo $emailOnlyAddress->get() . PHP_EOL;

$emptyAddress = new Address();
var_dump($emptyAddress->get());
```

Код выведет:

```text
Отдел продаж <sales@example.ru>
<sales@example.ru>
NULL
```

## Смотрите также

- [Address::getEncoded](get-encoded.md)
- [Address::getEmail](get-email.md)
