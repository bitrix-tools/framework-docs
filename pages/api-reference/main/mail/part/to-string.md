---
title: Собрать часть целиком методом Part::toString
description: Метод Part::toString собирает строку части из заголовков, пустой строки и тела.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Part::toString` собирает строку части для письма. Он ставит заголовки, пустую строку между заголовками и телом, затем тело с кодированием.

Сигнатура метода в классе `Bitrix\Main\Mail\Part`:

```php
public function toString()
```

## Возвращаемое значение

Метод возвращает строку части. Строка собрана из результата [toStringHeaders](to-string-headers.md), перевода строки части и результата [toStringBody](to-string-body.md).

## Особенности

Заголовки и тело метод собирает заново при каждом вызове, поэтому результат учитывает текущие значения из [addHeader](add-header.md), [setBody](set-body.md) и [setEol](set-eol.md).

Пустая строка между заголовками и телом получается из перевода строки после последнего заголовка и еще одного перевода строки. Тело в конце завершается переводами строки, которые добавляет [toStringBody](to-string-body.md).

Части объединяет класс `Multipart`, он вызывает метод через преобразование объекта к строке. Метод [__toString](to-string-magic.md) возвращает тот же результат.

## Примеры

В выводе переводы строки невидимы, поэтому пример печатает результат через `json_encode`. Символы `\r\n\r\n` после заголовков означают пустую строку.

**Пример.** Код собирает часть с двумя заголовками и телом в кодировке `base64`:

```php
<?php
use Bitrix\Main\Mail\Part;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$part = (new Part())
    ->addHeader('Content-Type', 'text/plain; charset=UTF-8')
    ->addHeader('Content-Transfer-Encoding', 'base64')
    ->setBody('Заказ №42 принят');

echo json_encode($part->toString(), JSON_UNESCAPED_UNICODE) . PHP_EOL;
```

Код выведет:

```text
"Content-Type: text\/plain; charset=UTF-8\r\nContent-Transfer-Encoding: base64\r\n\r\n0JfQsNC60LDQtyDihJY0MiDQv9GA0LjQvdGP0YI=\r\n\r\n"
```

## Смотрите также

- [toStringHeaders](to-string-headers.md)
- [toStringBody](to-string-body.md)
- [__toString](to-string-magic.md)
