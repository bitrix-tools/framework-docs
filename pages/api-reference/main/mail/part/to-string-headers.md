---
title: Собрать заголовки строкой методом Part::toStringHeaders
description: 'Метод Part::toStringHeaders собирает заголовки части в строку в виде «Имя: значение», а часть без заголовков дает пустую строку.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Part::toStringHeaders` собирает заголовки части в строку. Каждый заголовок метод записывает в виде `Имя: значение` и завершает переводом строки части.

Сигнатура метода в классе `Bitrix\Main\Mail\Part`:

```php
public function toStringHeaders()
```

## Возвращаемое значение

Метод возвращает строку с заголовками. Если заголовков нет, метод возвращает пустую строку.

## Особенности

Метод не кодирует значения заголовков и не добавляет служебные заголовки. Значения попадают в строку в том виде, в котором их записал [addHeader](add-header.md).

После двоеточия метод ставит один пробел. Перевод строки после последнего заголовка тоже попадает в результат.

## Примеры

В выводе переводы строки невидимы, поэтому пример печатает результат через `json_encode`. Символы `\r\n` в выводе означают перевод строки.

**Пример.** Код собирает заголовки заполненной и пустой части:

```php
<?php
use Bitrix\Main\Mail\Part;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$part = (new Part())
    ->addHeader('Content-Type', 'text/plain; charset=UTF-8')
    ->addHeader('Content-Transfer-Encoding', 'base64');

echo json_encode($part->toStringHeaders()) . PHP_EOL;
echo json_encode((new Part())->toStringHeaders()) . PHP_EOL;
```

Код выведет:

```text
"Content-Type: text\/plain; charset=UTF-8\r\nContent-Transfer-Encoding: base64\r\n"
""
```

## Смотрите также

- [toString](to-string.md)
- [addHeader](add-header.md)
- [getHeaders](get-headers.md)
