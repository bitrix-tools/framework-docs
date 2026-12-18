---
title: Задать получателя методом Mail::setTo
description: Метод Mail::setTo сохраняет получателя письма и возвращает объект для цепочки вызовов. Значение обрезается от пробелов по краям, пустое значение заменяется на null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::setTo` сохраняет получателя письма. Значение обрезается от пробелов по краям. Готовое для отправки значение возвращает [getTo](get-to.md).

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public function setTo($to)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| to\* | `string` | Получатель. Допускается адрес с именем, например `Магазин <shop@example.ru>` |

## Возвращаемое значение

Метод возвращает этот же объект, поэтому вызов можно ставить в цепочку.

## Особенности

Пустое значение метод заменяет на `null`. В этом случае [canSend](can-send.md) запрещает отправку.

Метод сохраняет адрес как есть, а домен в Punycode переводит [getTo](get-to.md).

## Примеры

**Пример.** Код передает получателя с пробелами по краям и меняет его:

```php
<?php
use Bitrix\Main\Mail\Mail;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$params = [
    'SUBJECT' => 'Заказ №42 принят',
    'BODY' => 'Ваш заказ №42 принят',
    'HEADER' => ['From' => 'shop@example.ru'],
    'CHARSET' => 'UTF-8',
    'CONTENT_TYPE' => 'text',
];

$mail = new Mail(['TO' => ' demo@example.ru '] + $params);
echo '[' . $mail->getTo() . ']' . PHP_EOL;

var_dump($mail->setTo('client@example.ru') === $mail);
echo $mail->getTo() . PHP_EOL;
```

Код выведет:

```text
[demo@example.ru]
bool(true)
client@example.ru
```

Квадратные скобки в выводе показывают, что пробелов вокруг адреса не осталось.

## Смотрите также

- [getTo](get-to.md)
- [canSend](can-send.md)
- [Mail](index.md)
