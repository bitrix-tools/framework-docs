---
title: Получить заголовки части Multipart::toStringHeaders
description: Метод Multipart::toStringHeaders возвращает заголовки составной части. Без частей он возвращает пустую строку, с одной частью — заголовки этой части.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Multipart::toStringHeaders` возвращает заголовки строкой. Результат зависит от числа вложенных частей. Без частей метод возвращает пустую строку, с одной частью — заголовки этой части, с двумя и более — собственные заголовки составной части.

Сигнатура метода в классе `Bitrix\Main\Mail\Multipart`:

```php
public function toStringHeaders()
```

## Возвращаемое значение

| Частей | Что возвращает |
| --- | --- |
| Ноль | Пустую строку |
| Одна | Заголовки единственной части без разделителей и без заголовка составной части |
| Две и более | Собственные заголовки составной части, в том числе `Content-Type` с разделителем |

## Особенности

При двух и более частях метод вызывает `Part::toStringHeaders` и возвращает все заголовки объекта. Каждый заголовок заканчивается переводом строки части.

При одной части метод возвращает заголовки вложенной части. Заголовок `Content-Type` самой составной части в результат не попадает.

## Примеры

**Пример.** Код проверяет пустой объект, затем выводит заголовки объекта с одной частью и объекта с двумя частями. В выводе разделитель заменен меткой `[boundary]`, а перевод строки в конце заголовков обрезан.

```php
<?php
use Bitrix\Main\Mail\Multipart;
use Bitrix\Main\Mail\Part;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$empty = new Multipart();
var_dump($empty->toStringHeaders() === '');

$single = (new Multipart())->setEol("\n");
$single->addPart((new Part())->addHeader('Content-Type', 'text/plain; charset=UTF-8'));
echo rtrim($single->toStringHeaders()), PHP_EOL;

$double = (new Multipart())->setEol("\n");
$double->addPart((new Part())->setBody('Первая часть'));
$double->addPart((new Part())->setBody('Вторая часть'));

preg_match('/boundary="([^"]+)"/', $double->getHeader('Content-Type'), $match);

echo str_replace($match[1], '[boundary]', rtrim($double->toStringHeaders()));
```

Код выведет:

```text
bool(true)
Content-Type: text/plain; charset=UTF-8
Content-Type: multipart/mixed; boundary="[boundary]"
```

## Смотрите также

- [Multipart::toStringBody](to-string-body.md)
- [Multipart::setContentType](set-content-type.md)
- [Part::toStringHeaders](../part/to-string-headers.md)
