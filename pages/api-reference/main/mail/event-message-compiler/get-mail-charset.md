---
title: Получить кодировку письма EventMessageCompiler::getMailCharset
description: Метод EventMessageCompiler::getMailCharset возвращает кодировку письма из параметров CHARSET. Значение доступно сразу после создания объекта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageCompiler::getMailCharset` возвращает кодировку письма. Значение приходит из параметра `CHARSET` и не меняется при сборке.

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageCompiler`:

```php
public function getMailCharset()
```

## Возвращаемое значение

Метод возвращает кодировку строкой, например `UTF-8`. Значение доступно сразу после создания объекта, потому что [конструктор](construct.md) записывает его до сборки письма.

## Особенности

Кодировку метод не проверяет и не приводит к верхнему или нижнему регистру. Он возвращает значение в том виде, в котором оно передано в параметрах.

В ядре кодировку выбирает [`Event::handleEvent`](../event/handle-event.md) по региональным настройкам первого сайта события.

## Примеры

**Пример.** Код читает кодировку до и после сборки письма:

```php
<?php
use Bitrix\Main\Mail\EventMessageCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$params = [
    'FIELDS' => [],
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
    'CHARSET' => 'windows-1251',
];

$compiler = new EventMessageCompiler($params);

echo $compiler->getMailCharset() . PHP_EOL;

$compiler->compile();

echo $compiler->getMailCharset() . PHP_EOL;
```

Код выведет:

```text
windows-1251
windows-1251
```

## Смотрите также

- [EventMessageCompiler::__construct](construct.md)
