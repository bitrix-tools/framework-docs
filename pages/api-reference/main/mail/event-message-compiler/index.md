---
title: EventMessageCompiler — сборка письма по почтовому шаблону
description: Класс Bitrix\Main\Mail\EventMessageCompiler собирает письмо из почтового шаблона и полей события. Методы класса возвращают получателя, тему, заголовки, тело и вложения готового письма.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Mail`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `EventMessageCompiler` собирает письмо из почтового шаблона и полей события. Он подставляет поля вида `#ПОЛЕ#` в тему, получателя и заголовки, а тело шаблона выполняет через `EventMessageThemeCompiler`.

К классу приходят, когда нужны части письма по шаблону без отправки. Методы [getMailTo](get-mail-to.md), [getMailSubject](get-mail-subject.md), [getMailHeaders](get-mail-headers.md), [getMailBody](get-mail-body.md) и [getMailAttachment](get-mail-attachment.md) возвращают готовые значения для отправки.

В ядре класс создается в [`Event::handleEvent`](../event/handle-event.md), который передает поля события и найденный почтовый шаблон. Полученные значения уходят в [`Mail::send`](../mail/send.md). Сам класс письмо не отправляет.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает объект и подготавливает поля сайта и события | |
| [createInstance](create-instance.md) | Создает объект через фабричный метод | |
| [compile](compile.md) | Собирает письмо и заполняет все его поля | |
| [getMailBody](get-mail-body.md) | Возвращает тело письма | |
| [getMailCharset](get-mail-charset.md) | Возвращает кодировку письма | |
| [getMailContentType](get-mail-content-type.md) | Возвращает тип содержимого письма | |
| [getMailAttachment](get-mail-attachment.md) | Возвращает вложения письма | |
| [getMailHeaders](get-mail-headers.md) | Возвращает заголовки письма | |
| [getMailId](get-mail-id.md) | Возвращает идентификатор письма | |
| [getMailSubject](get-mail-subject.md) | Возвращает тему письма | |
| [getMailTo](get-mail-to.md) | Возвращает получателей письма | |
| [toString](to-string.md) | Возвращает все поля письма одной строкой | |

## Порядок сборки письма

Метод [compile](compile.md) вызывает защищенные методы в фиксированном порядке. Каждый из них заполняет свое поле объекта.

1. `setMailHeaders` собирает заголовки письма.
2. `setMailId` собирает идентификатор письма.
3. `setMailContentType` записывает тип содержимого из шаблона.
4. `setMailTo` подставляет поля в получателей.
5. `setMailSubject` подставляет поля в тему.
6. `setMailBody` выполняет тело шаблона.
7. `setMailAttachment` собирает вложения из шаблона и события.

Метки `#ПОЛЕ#` в заголовках, получателе и теме заменяет защищенный метод `replaceTemplate`. Поля сайта готовит защищенный метод `getSiteFieldsArray`, его вызывает конструктор. Эти методы нужны только внутри класса, прикладной код работает с методами из таблицы.

## Примеры

**Пример.** Код собирает письмо по шаблону с полями `ORDER_ID` и `EMAIL` и выводит получателя, тему и тело:

```php
<?php
use Bitrix\Main\Mail\EventMessageCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$compiler = new EventMessageCompiler([
    'FIELDS' => [
        'ORDER_ID' => '42',
        'EMAIL' => 'demo@example.ru',
    ],
    'MESSAGE' => [
        'ID' => 0,
        'BODY_TYPE' => 'text',
        'SUBJECT' => 'Заказ №#ORDER_ID#',
        'EMAIL_TO' => '#EMAIL#',
        'EMAIL_FROM' => '#DEFAULT_EMAIL_FROM#',
        'MESSAGE' => 'Заказ №#ORDER_ID# готов',
        'MESSAGE_PHP' => '',
    ],
    'SITE' => 's1',
    'CHARSET' => 'UTF-8',
]);

$compiler->compile();

echo $compiler->getMailTo() . PHP_EOL;
echo $compiler->getMailSubject() . PHP_EOL;
echo $compiler->getMailBody() . PHP_EOL;
```

Код выведет:

```text
demo@example.ru
Заказ №42
Заказ №42 готов
```

## Смотрите также

- [EventMessageCompiler::compile](compile.md)
- [EventMessageCompiler::getMailHeaders](get-mail-headers.md)
- [EventMessageCompiler::toString](to-string.md)
- [Mail](../mail/index.md)
