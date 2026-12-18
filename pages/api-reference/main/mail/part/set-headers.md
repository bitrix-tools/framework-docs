---
title: Заменить заголовки методом Part::setHeaders
description: Метод Part::setHeaders очищает прежние заголовки части и записывает новый набор.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Part::setHeaders` заменяет заголовки части. Сначала метод очищает прежний набор, затем записывает каждый заголовок из массива через [addHeader](add-header.md).

Сигнатура метода в классе `Bitrix\Main\Mail\Part`:

```php
public function setHeaders(array $headers)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| headers\* | `array` | Задает заголовки части. Ключ массива — имя заголовка, значение — текст заголовка |

## Возвращаемое значение

Метод возвращает этот же объект, поэтому вызов можно ставить в цепочку.

## Особенности

Метод не дополняет набор, а заменяет его. Заголовок, которого нет в новом массиве, из части исчезает.

Порядок заголовков в собранной строке совпадает с порядком ключей в массиве. Повторяющиеся ключи в массиве PHP оставляет в одном экземпляре.

## Примеры

**Пример.** Код заменяет заголовки и проверяет, что прежний заголовок `X-Draft` удален:

```php
<?php
use Bitrix\Main\Mail\Part;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$part = (new Part())
    ->addHeader('X-Draft', 'order-42')
    ->addHeader('Content-Type', 'text/html; charset=UTF-8');

$result = $part->setHeaders([
    'Content-Type' => 'text/plain; charset=UTF-8',
    'X-Demo' => 'order-42',
]);

var_dump($result === $part);
var_dump($part->getHeaders());
```

Код выведет:

```text
bool(true)
array(2) {
  ["Content-Type"]=>
  string(25) "text/plain; charset=UTF-8"
  ["X-Demo"]=>
  string(8) "order-42"
}
```

## Смотрите также

- [addHeader](add-header.md)
- [getHeaders](get-headers.md)
- [toStringHeaders](to-string-headers.md)
