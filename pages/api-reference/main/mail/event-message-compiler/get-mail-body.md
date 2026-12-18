---
title: Получить тело письма EventMessageCompiler::getMailBody
description: Метод EventMessageCompiler::getMailBody возвращает тело письма, собранное из шаблона. Для HTML-письма в тело добавляются поля HTML_ПОЛЕ и ссылка отписки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageCompiler::getMailBody` возвращает тело письма, собранное по шаблону. Тело собирает [compile](compile.md), который выполняет шаблон через `EventMessageThemeCompiler`.

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageCompiler`:

```php
public function getMailBody()
```

## Возвращаемое значение

Метод возвращает тело письма строкой. До вызова [compile](compile.md) значение не заполнено, и метод возвращает `NULL`.

## Особенности

Тело берется из ключа `MESSAGE_PHP`. Если он пуст, шаблон из ключа `MESSAGE` переводится в PHP, а при значении `ID` больше нуля результат записывается в почтовый шаблон.

Для HTML-письма к полям шаблона добавляются пары `HTML_ПОЛЕ` с экранированным значением и переносами строк. Поля без символа `<` дополнительно заменяются значениями с переносами строк. Так шаблон может вывести одно поле и как разметку, и как текст.

Для HTML-письма в поля шаблона добавляется ссылка отписки `MAIL_EVENTS_UNSUBSCRIBE_LINK`. Ее строит [`Tracking::getLinkUnsub`](../tracking/get-link-unsub.md) по первому получателю письма и имени события, поэтому ссылка появляется только после подстановки получателей.

## Примеры

**Пример.** Код собирает текстовое и HTML-письмо и выводит тело каждого:

```php
<?php
use Bitrix\Main\Mail\EventMessageCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$textParams = [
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

$textCompiler = new EventMessageCompiler($textParams);
$textCompiler->compile();

echo $textCompiler->getMailBody() . PHP_EOL;

$htmlParams = [
    'FIELDS' => [
        'ORDER_ID' => '42',
    ],
    'MESSAGE' => [
        'ID' => 0,
        'BODY_TYPE' => 'html',
        'SUBJECT' => 'Заказ №#ORDER_ID#',
        'EMAIL_TO' => 'demo@example.ru',
        'EMAIL_FROM' => 'shop@example.ru',
        'MESSAGE' => '<p>Заказ №#ORDER_ID# готов</p>',
        'MESSAGE_PHP' => '',
    ],
    'SITE' => 's1',
    'CHARSET' => 'UTF-8',
];

$htmlCompiler = new EventMessageCompiler($htmlParams);
$htmlCompiler->compile();

echo $htmlCompiler->getMailBody() . PHP_EOL;
```

Код выведет:

```text
Заказ №42 готов
<p>Заказ №42 готов</p>
```

## Смотрите также

- [EventMessageCompiler::compile](compile.md)
- [EventMessageCompiler::getMailContentType](get-mail-content-type.md)
