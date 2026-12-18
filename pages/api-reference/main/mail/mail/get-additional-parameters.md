---
title: Получить параметры отправки Mail::getAdditionalParameters
description: Метод Mail::getAdditionalParameters возвращает дополнительные параметры, которые получает функция отправки письма.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::getAdditionalParameters` возвращает дополнительные параметры отправки. Значение задает [setAdditionalParameters](set-additional-parameters.md), а по умолчанию оно берется из опции `mail_additional_parameters`.

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public function getAdditionalParameters()
```

## Возвращаемое значение

Метод возвращает строку параметров. Если параметры не заданы и опция пуста, метод возвращает пустую строку.

## Примеры

**Пример.** Код задает параметры и выводит значение, которое получит функция отправки:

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

$mail->setAdditionalParameters('-f shop@example.ru');

echo $mail->getAdditionalParameters() . PHP_EOL;
```

Код выведет:

```text
-f shop@example.ru
```

## Смотрите также

- [setAdditionalParameters](set-additional-parameters.md)
- [send](send.md)
- [Mail](index.md)
