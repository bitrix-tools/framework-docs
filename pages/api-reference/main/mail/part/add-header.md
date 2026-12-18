---
title: Добавить заголовок методом Part::addHeader
description: Метод Part::addHeader записывает заголовок части, заменяет заголовок с тем же именем и возвращает объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Part::addHeader` записывает заголовок части. Если заголовок с таким именем уже есть, метод заменяет его значение, а не добавляет второй заголовок.

Сигнатура метода в классе `Bitrix\Main\Mail\Part`:

```php
public function addHeader($name, $value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя заголовка. Имя становится ключом массива заголовков |
| value\* | `string` | Задает значение заголовка |

## Возвращаемое значение

Метод возвращает этот же объект, поэтому вызов можно ставить в цепочку.

## Особенности

Имена заголовков метод сравнивает с учетом регистра, потому что использует их как ключи массива. Заголовки `X-Demo` и `x-demo` дают две записи в массиве.

Метод не проверяет имя и значение заголовка. Строку `Имя: значение` из массива собирает [toStringHeaders](to-string-headers.md).

## Примеры

**Пример.** Код добавляет заголовки и дважды записывает заголовок `X-Demo`:

```php
<?php
use Bitrix\Main\Mail\Part;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$part = new Part();

$result = $part->addHeader('Content-Type', 'text/plain; charset=UTF-8');
$part->addHeader('X-Demo', 'order-42');
$part->addHeader('X-Demo', 'order-43');

var_dump($result === $part);
var_dump($part->getHeaders());
var_dump($part->getHeader('X-Demo'));
```

Код выведет:

```text
bool(true)
array(2) {
  ["Content-Type"]=>
  string(25) "text/plain; charset=UTF-8"
  ["X-Demo"]=>
  string(8) "order-43"
}
string(8) "order-43"
```

## Смотрите также

- [setHeaders](set-headers.md)
- [getHeader](get-header.md)
- [toStringHeaders](to-string-headers.md)
