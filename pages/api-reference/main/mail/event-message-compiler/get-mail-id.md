---
title: Получить идентификатор письма EventMessageCompiler::getMailId
description: Метод EventMessageCompiler::getMailId возвращает идентификатор письма вида «идентификатор события.идентификатор шаблона» с датой события. Без одного из идентификаторов метод возвращает пустую строку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageCompiler::getMailId` возвращает идентификатор письма для заголовка `Message-ID`. Идентификатор собирает [compile](compile.md) из идентификатора события, идентификатора шаблона и даты события.

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageCompiler`:

```php
public function getMailId()
```

## Возвращаемое значение

Метод возвращает строку вида `<ID события>.<ID шаблона> (<дата события>)`. Дата добавляется, только если ключ `DATE_INSERT` события не пуст.

Если в данных события нет ключа `ID` или в шаблоне нет ключа `ID`, метод возвращает пустую строку. До вызова [compile](compile.md) значение не заполнено, и метод возвращает `NULL`.

## Примеры

**Пример.** Код собирает идентификатор с датой, без даты и без идентификатора события:

```php
<?php
use Bitrix\Main\Mail\EventMessageCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$params = [
    'FIELDS' => [],
    'MESSAGE' => [
        'ID' => 5,
        'BODY_TYPE' => 'text',
        'SUBJECT' => 'Заказ №#ORDER_ID#',
        'EMAIL_TO' => 'demo@example.ru',
        'EMAIL_FROM' => 'shop@example.ru',
        'MESSAGE' => 'Заказ №#ORDER_ID# готов',
        'MESSAGE_PHP' => 'Заказ №<?=$arParams["ORDER_ID"];?> готов',
    ],
    'EVENT' => [
        'ID' => 7,
        'DATE_INSERT' => '2026-01-15 10:00:00',
    ],
    'SITE' => 's1',
    'CHARSET' => 'UTF-8',
];

$compiler = new EventMessageCompiler($params);
$compiler->compile();

echo $compiler->getMailId() . PHP_EOL;

unset($params['EVENT']['DATE_INSERT']);

$anotherCompiler = new EventMessageCompiler($params);
$anotherCompiler->compile();

echo $anotherCompiler->getMailId() . PHP_EOL;

unset($params['EVENT']['ID']);

$noEventCompiler = new EventMessageCompiler($params);
$noEventCompiler->compile();

var_dump($noEventCompiler->getMailId());
```

Код выведет:

```text
7.5 (2026-01-15 10:00:00)
7.5
string(0) ""
```

## Смотрите также

- [EventMessageCompiler::compile](compile.md)
- [EventMessageCompiler::getMailHeaders](get-mail-headers.md)
