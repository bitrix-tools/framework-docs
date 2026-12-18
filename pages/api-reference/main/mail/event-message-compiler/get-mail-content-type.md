---
title: Получить тип содержимого EventMessageCompiler::getMailContentType
description: Метод EventMessageCompiler::getMailContentType возвращает тип содержимого письма из ключа шаблона BODY_TYPE. Значение появляется после вызова compile.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageCompiler::getMailContentType` возвращает тип содержимого письма. Тип записывает [compile](compile.md) из ключа `BODY_TYPE` почтового шаблона.

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageCompiler`:

```php
public function getMailContentType()
```

## Возвращаемое значение

Метод возвращает тип содержимого строкой, `html` или `text`. До вызова [compile](compile.md) значение не заполнено, и метод возвращает `NULL`.

## Особенности

Значение берется из шаблона без преобразования. Если в `BODY_TYPE` передано другое значение, метод вернет его же, а тело письма будет собрано как текст, потому что HTML выбирается только по значению `html`.

## Примеры

**Пример.** Код читает тип содержимого текстового и HTML-письма:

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
    'CHARSET' => 'UTF-8',
];

$compiler = new EventMessageCompiler($params);
$compiler->compile();

echo $compiler->getMailContentType() . PHP_EOL;

$params['MESSAGE']['BODY_TYPE'] = 'html';

$htmlCompiler = new EventMessageCompiler($params);
$htmlCompiler->compile();

echo $htmlCompiler->getMailContentType() . PHP_EOL;
```

Код выведет:

```text
text
html
```

## Смотрите также

- [EventMessageCompiler::compile](compile.md)
- [EventMessageCompiler::getMailBody](get-mail-body.md)
