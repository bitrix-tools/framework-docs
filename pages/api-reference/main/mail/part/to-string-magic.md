---
title: Привести часть к строке методом Part::__toString
description: Магический метод Part::__toString возвращает строку части при приведении объекта к строке, результат совпадает с вызовом toString.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Part::__toString` вызывается, когда объект части приводят к строке. Метод возвращает результат [toString](to-string.md), поэтому отдельной сборки нет.

Сигнатура метода в классе `Bitrix\Main\Mail\Part`:

```php
public function __toString()
```

## Возвращаемое значение

Метод возвращает строку части с заголовками, пустой строкой и телом. Значение совпадает с результатом метода [toString](to-string.md).

## Особенности

PHP вызывает метод при преобразовании объекта к строке, например в конкатенации или при передаче в функцию, которой нужна строка. Явный вызов метода тоже работает и дает тот же результат.

Класс [`Multipart`](../multipart/index.md) собирает тело из частей через это преобразование, поэтому части не нужно собирать отдельно перед добавлением.

## Примеры

В выводе переводы строки невидимы, поэтому пример печатает результат через `json_encode`.

**Пример.** Код сравнивает строку из преобразования с результатом метода `toString`:

```php
<?php
use Bitrix\Main\Mail\Part;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$part = (new Part())
    ->addHeader('Content-Type', 'text/plain; charset=UTF-8')
    ->addHeader('Content-Transfer-Encoding', 'base64')
    ->setBody('Заказ №42 принят');

var_dump((string) $part === $part->toString());
echo json_encode((string) $part, JSON_UNESCAPED_UNICODE) . PHP_EOL;
```

Код выведет:

```text
bool(true)
"Content-Type: text\/plain; charset=UTF-8\r\nContent-Transfer-Encoding: base64\r\n\r\n0JfQsNC60LDQtyDihJY0MiDQv9GA0LjQvdGP0YI=\r\n\r\n"
```

## Смотрите также

- [toString](to-string.md)
- [toStringBody](to-string-body.md)
