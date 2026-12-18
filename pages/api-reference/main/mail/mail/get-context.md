---
title: Получить контекст отправки Mail::getContext
description: Метод Mail::getContext возвращает контекст отправки письма. Контекст передают в параметре CONTEXT, без него метод возвращает null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::getContext` возвращает контекст отправки. Объект контекста задает настройки конкретного письма, например категорию и SMTP-подключение. Контекст передают в параметре `CONTEXT` [конструктора](construct.md).

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public function getContext()
```

## Возвращаемое значение

Метод возвращает объект [Context](../context/index.md) или `null`, если контекст не передан.

## Особенности

Конструктор принимает ключ `CONTEXT`, только если передан объект. Значение другого типа он пропускает, и метод возвращает `null`.

Контекст уходит в функцию отправки шестым аргументом. Ошибку отправки [sendResult](send-result.md) читает именно из контекста.

## Примеры

**Пример.** Код проверяет контекст без параметра и с объектом контекста:

```php
<?php
use Bitrix\Main\Mail\Context;
use Bitrix\Main\Mail\Mail;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$params = [
    'TO' => 'demo@example.ru',
    'SUBJECT' => 'Заказ №42 принят',
    'BODY' => 'Ваш заказ №42 принят',
    'HEADER' => ['From' => 'shop@example.ru'],
    'CHARSET' => 'UTF-8',
    'CONTENT_TYPE' => 'text',
];

$mail = new Mail($params);
var_dump($mail->getContext());

$context = new Context();
$context->setCategory('demo');

$mail = new Mail($params + ['CONTEXT' => $context]);
var_dump($mail->getContext() === $context);
```

Код выведет:

```text
NULL
bool(true)
```

## Смотрите также

- [Context](../context/index.md)
- [sendResult](send-result.md)
- [__construct](construct.md)
