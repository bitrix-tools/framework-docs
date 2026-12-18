---
title: Задать перевод строки методом Part::setEol
description: Метод Part::setEol записывает перевод строки части, который она использует в заголовках и в теле.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Part::setEol` записывает перевод строки части. Новое значение часть применяет при сборке заголовков и тела, поэтому перевод строки можно задать после того, как заголовки и тело уже заполнены.

Сигнатура метода в классе `Bitrix\Main\Mail\Part`:

```php
public function setEol($eol)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| eol\* | `string` | Задает перевод строки, например `\r\n` или `\n` |

## Возвращаемое значение

Метод возвращает этот же объект, поэтому вызов можно ставить в цепочку.

## Особенности

Метод меняет только значение перевода строки. Заголовки и тело он не пересобирает, это происходит при вызове [toString](to-string.md), [toStringHeaders](to-string-headers.md) и [toStringBody](to-string-body.md).

Новое значение попадает в тело с кодировкой `base64` как перевод строки и в конец тела.

## Примеры

**Пример.** Код задает перевод строки `\n` и собирает тело с кодировкой `base64`:

```php
<?php
use Bitrix\Main\Mail\Part;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$part = (new Part())
    ->addHeader('Content-Type', 'text/plain; charset=UTF-8')
    ->addHeader('Content-Transfer-Encoding', 'base64')
    ->setBody('Заказ №42 принят');

$result = $part->setEol("\n");

var_dump($result === $part);
var_dump(bin2hex($part->getEol()));

echo json_encode($part->toStringBody(), JSON_UNESCAPED_UNICODE) . PHP_EOL;
```

Код выведет:

```text
bool(true)
string(2) "0a"
"0JfQsNC60LDQtyDihJY0MiDQv9GA0LjQvdGP0YI=\n\n"
```

Тело в выводе записано через `json_encode`, поэтому переводы строки видны как `\n`.

## Смотрите также

- [getEol](get-eol.md)
- [toStringBody](to-string-body.md)
- [__construct](construct.md)
