---
title: Получить заголовки методом Part::getHeaders
description: Метод Part::getHeaders возвращает все заголовки части массивом, где ключ — имя заголовка, а значение — текст заголовка.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Part::getHeaders` возвращает заголовки части в том виде, в котором они хранятся. Значения метод не кодирует и служебные заголовки не добавляет.

Сигнатура метода в классе `Bitrix\Main\Mail\Part`:

```php
public function getHeaders()
```

## Возвращаемое значение

Метод возвращает массив заголовков. Ключ массива — имя заголовка, значение — текст заголовка. Если заголовков нет, метод возвращает пустой массив.

## Особенности

Метод возвращает копию массива, поэтому изменение результата не меняет заголовки части. Для правки набора служат [addHeader](add-header.md) и [setHeaders](set-headers.md).

Строку заголовков для письма собирает [toStringHeaders](to-string-headers.md).

## Примеры

**Пример.** Код читает заголовки заполненной и пустой части:

```php
<?php
use Bitrix\Main\Mail\Part;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$part = (new Part())
    ->addHeader('Content-Type', 'text/plain; charset=UTF-8')
    ->addHeader('Content-Transfer-Encoding', 'base64');

var_dump($part->getHeaders());

var_dump((new Part())->getHeaders());
```

Код выведет:

```text
array(2) {
  ["Content-Type"]=>
  string(25) "text/plain; charset=UTF-8"
  ["Content-Transfer-Encoding"]=>
  string(6) "base64"
}
array(0) {
}
```

## Смотрите также

- [getHeader](get-header.md)
- [setHeaders](set-headers.md)
- [addHeader](add-header.md)
