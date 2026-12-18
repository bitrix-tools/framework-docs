---
title: Вывести письмо целиком методом Mail::dump
description: Метод Mail::dump возвращает все части письма одной строкой с разделителями. Он собирает получателя, тему, заголовки, тело и дополнительные параметры.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::dump` возвращает все части письма одной строкой. Каждую часть он помечает разделителем из пяти дефисов и названием. Метод удобен для отладки сборки письма.

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public function dump()
```

## Возвращаемое значение

Метод возвращает строку с частями письма в таком порядке.

1. `TO` — значение из [getTo](get-to.md).
2. `SUBJECT` — значение из [getSubject](get-subject.md).
3. `HEADERS` — значение из [getHeaders](get-headers.md).
4. `BODY` — значение из [getBody](get-body.md).
5. `ADDITIONAL PARAMETERS` — значение из [getAdditionalParameters](get-additional-parameters.md).

## Особенности

Метод ничего не меняет в объекте. Тело и заголовки он получает заново, поэтому в выводе оказывается текущее состояние письма. Значения зависят от настроек установки, в том числе от заголовка `Date` и от разделителей MIME.

## Примеры

**Пример.** Код проверяет, что в строке есть все разделы письма:

```php
<?php
use Bitrix\Main\Mail\Mail;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$mail = new Mail([
    'TO' => 'demo@example.ru',
    'SUBJECT' => 'Заказ №42 принят',
    'BODY' => 'Ваш заказ №42 принят',
    'HEADER' => ['From' => 'shop@example.ru'],
    'CHARSET' => 'UTF-8',
    'CONTENT_TYPE' => 'text',
]);

$result = $mail->dump();

var_dump(str_contains($result, '-----TO-----'));
var_dump(str_contains($result, '-----SUBJECT-----'));
var_dump(str_contains($result, '-----HEADERS-----'));
var_dump(str_contains($result, '-----BODY-----'));
var_dump(str_contains($result, '-----ADDITIONAL PARAMETERS-----'));
```

Код выведет:

```text
bool(true)
bool(true)
bool(true)
bool(true)
bool(true)
```

## Смотрите также

- [getBody](get-body.md)
- [getHeaders](get-headers.md)
- [Mail](index.md)
