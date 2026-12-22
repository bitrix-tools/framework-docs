---
title: Получить тему письма EventMessageCompiler::getMailSubject
description: 'Метод EventMessageCompiler::getMailSubject возвращает тему письма с подставленными полями события. Поля вида #ПОЛЕ# заменяются значениями из FIELDS и полей сайта.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageCompiler::getMailSubject` возвращает тему письма. Тему собирает [compile](compile.md), подставляя в шаблон поля события и поля сайта.

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageCompiler`:

```php
public function getMailSubject()
```

## Возвращаемое значение

Метод возвращает тему письма строкой. До вызова [compile](compile.md) значение не заполнено, и метод возвращает `NULL`.

## Особенности

Метод заменяет в теме конструкции вида `#ПОЛЕ#` значениями полей. Поле, которого нет среди полей события и сайта, остается в теме без изменений.

Символы `#` и `%` в значении поля не ломают подстановку следующих полей. Метод временно заменяет их служебными метками и возвращает обратно после всех замен.

## Примеры

**Пример.** Код подставляет номер заказа в тему письма:

```php
<?php
use Bitrix\Main\Mail\EventMessageCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$params = [
    'FIELDS' => [
        'ORDER_ID' => '42',
    ],
    'MESSAGE' => [
        'ID' => 0,
        'BODY_TYPE' => 'text',
        'SUBJECT' => 'Заказ №#ORDER_ID#',
        'EMAIL_TO' => 'demo@example.ru',
        'EMAIL_FROM' => 'shop@example.ru',
        'MESSAGE' => 'Заказ №#ORDER_ID# готов',
        'MESSAGE_PHP' => '',
    ],
    'SITE' => 's1',
    'CHARSET' => 'UTF-8',
];

$compiler = new EventMessageCompiler($params);
$compiler->compile();

echo $compiler->getMailSubject() . PHP_EOL;
```

Код выведет:

```text
Заказ №42
```

## Смотрите также

- [EventMessageCompiler::getMailTo](get-mail-to.md)
- [EventMessageCompiler::compile](compile.md)
