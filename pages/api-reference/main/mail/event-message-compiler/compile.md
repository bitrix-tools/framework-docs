---
title: Собрать письмо EventMessageCompiler::compile
description: Метод EventMessageCompiler::compile собирает письмо по шаблону и полям события и заполняет получателя, тему, заголовки, тело и вложения. До вызова методы getMail* возвращают NULL.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageCompiler::compile` собирает письмо по шаблону и полям события. Он заполняет все поля объекта, которые затем читают методы `getMail*`. Метод вызывается из `Event::handleEvent` после создания объекта.

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageCompiler`:

```php
public function compile()
```

## Возвращаемое значение

Метод ничего не возвращает. Результат сборки доступен через методы [getMailHeaders](get-mail-headers.md), [getMailId](get-mail-id.md), [getMailContentType](get-mail-content-type.md), [getMailTo](get-mail-to.md), [getMailSubject](get-mail-subject.md), [getMailBody](get-mail-body.md) и [getMailAttachment](get-mail-attachment.md).

## Особенности

Метод вызывает защищенные методы в фиксированном порядке. Сначала собираются заголовки, затем идентификатор письма и тип содержимого. После них подставляются поля в получателей и тему, выполняется тело шаблона и собираются вложения. Каждый защищенный метод заполняет свое поле объекта.

Тело письма выполняет [`EventMessageThemeCompiler`](../event-message-theme-compiler/index.md). Если ключ `MESSAGE_PHP` пуст, метод переводит шаблон из `MESSAGE` в PHP, а при значении `ID` больше нуля записывает результат в шаблон письма. Это единственное место, где сборка письма меняет данные шаблона.

## Примеры

**Пример.** Код читает тему до сборки и выводит поля собранного письма:

```php
<?php
use Bitrix\Main\Mail\EventMessageCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$params = [
    'FIELDS' => [
        'ORDER_ID' => '42',
        'EMAIL' => 'demo@example.ru',
    ],
    'MESSAGE' => [
        'ID' => 0,
        'BODY_TYPE' => 'text',
        'SUBJECT' => 'Заказ №#ORDER_ID#',
        'EMAIL_TO' => '#EMAIL#',
        'EMAIL_FROM' => 'shop@example.ru',
        'MESSAGE' => 'Заказ №#ORDER_ID# готов',
        'MESSAGE_PHP' => '',
    ],
    'SITE' => 's1',
    'CHARSET' => 'UTF-8',
];

$compiler = new EventMessageCompiler($params);

var_dump($compiler->getMailSubject());

$compiler->compile();

echo $compiler->getMailTo() . PHP_EOL;
echo $compiler->getMailSubject() . PHP_EOL;
echo $compiler->getMailContentType() . PHP_EOL;
echo $compiler->getMailBody() . PHP_EOL;
```

Код выведет:

```text
NULL
demo@example.ru
Заказ №42
text
Заказ №42 готов
```

## Смотрите также

- [EventMessageCompiler::__construct](construct.md)
- [EventMessageCompiler::toString](to-string.md)
