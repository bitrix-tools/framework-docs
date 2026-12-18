---
title: Задать тему методом Mail::setSubject
description: Метод Mail::setSubject сохраняет тему письма и возвращает объект для цепочки вызовов. Кодирование темы выполняет метод getSubject.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::setSubject` сохраняет тему письма. Значение хранится как есть, а кодирует его [getSubject](get-subject.md) при включенной опции `convert_mail_header`.

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public function setSubject($subject)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| subject\* | `string` | Тема письма |

## Возвращаемое значение

Метод возвращает этот же объект, поэтому вызов можно ставить в цепочку.

## Примеры

**Пример.** Код меняет тему и выводит значение, которое уйдет в письмо:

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

var_dump($mail->setSubject('Заказ №43 принят') === $mail);
echo $mail->getSubject() . PHP_EOL;
```

Код выведет:

```text
bool(true)
=?UTF-8?B?0JfQsNC60LDQtyDihJY0MyDQv9GA0LjQvdGP0YI=?=
```

## Смотрите также

- [getSubject](get-subject.md)
- [setHeaders](set-headers.md)
- [Mail](index.md)
