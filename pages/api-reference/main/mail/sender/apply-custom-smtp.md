---
title: Подставить SMTP-настройки при отправке Sender::applyCustomSmtp
description: Метод Sender::applyCustomSmtp работает обработчиком события OnBeforePhpMail. Он подставляет SMTP-настройки отправителя в контекст письма и отклоняет отправку, если адрес From не совпадает с выбранным отправителем.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::applyCustomSmtp` выбирает отправителя для исходящего письма и записывает его SMTP-настройки в контекст письма. Вызывать метод напрямую не нужно, Главный модуль регистрирует его обработчиком события `OnBeforePhpMail`.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
public static
\Bitrix\Main\Mail\Sender::applyCustomSmtp(
    $event
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| event\* | `\Bitrix\Main\Event` | Событие `OnBeforePhpMail`. Метод читает параметр `arguments` с полями `additional_headers` и `context` |

## Возвращаемое значение

Метод возвращает `\Bitrix\Main\EventResult` с типом `ERROR`, когда отклоняет отправку. В остальных случаях метод ничего не возвращает.

## Особенности

Метод работает только с контекстом `\Bitrix\Main\Mail\Context`. Без контекста и при выключенной автоматической подстановке SMTP он завершается сразу.

Адрес письма метод берет из заголовка `From`. Адрес, имя и идентичность отправителя он получает из контекста.

Если настройки отправителя найдены, метод сравнивает адрес отправителя с адресом из заголовка `From` без учета регистра. При расхождении он записывает в контекст ошибку с кодом `ADDRESS_MISMATCH_ERROR` и возвращает результат с типом `ERROR`. Отправку в этом случае отменяет [Mail::sendResult](../mail/send-result.md), он берет ошибку из контекста.

Готовый SMTP-контекст метод не переопределяет. Если у контекста уже есть хост SMTP или письмо содержит заголовок `X-Bitrix-Mail-SMTP-Host`, подстановки не будет.

Без идентичности отправителя метод ищет запись по адресу письма. Идентичность без пригодной записи переходит к выбору по адресу, пока опция `IDENTITY_ADDRESS_FALLBACK_OPTION` не равна `N`.

## Примеры

**Пример.** Адрес в заголовке `From` не совпадает с адресом выбранного отправителя, поэтому метод отклоняет отправку:

```php
<?php
use Bitrix\Main\Event;
use Bitrix\Main\Mail\Context;
use Bitrix\Main\Mail\Sender;
use Bitrix\Main\Mail\Sender\Identity;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$senderId = 0;
try
{
    $result = Sender::add([
        'EMAIL' => 'demo@example.ru',
        'NAME' => 'Demo Sender',
        'IS_CONFIRMED' => true,
        'OPTIONS' => [
            'smtp' => [
                'server' => 'smtp.example.ru',
                'port' => 25,
                'protocol' => 'smtp',
                'login' => 'demo@example.ru',
                'password' => 'demo-password',
            ],
        ],
    ]);
    $senderId = (int)$result['senderId'];

    $context = (new Context())->setSenderIdentity(Identity::fromSender($senderId));
    $arguments = (object)[
        'to' => 'receiver@example.ru',
        'subject' => 'Demo subject',
        'message' => 'Demo body',
        'additional_headers' => 'From: other@example.ru',
        'additional_parameters' => '',
        'context' => $context,
    ];

    $eventResult = Sender::applyCustomSmtp(new Event('main', 'OnBeforePhpMail', ['arguments' => $arguments]));

    echo $context->getSendingError()->getCode(), PHP_EOL;
    echo get_class($eventResult);
}
finally
{
    if ($senderId > 0)
    {
        Sender::delete([$senderId]);
    }
}
```

Код выведет:

```text
MAIL_SENDER_ADDRESS_MISMATCH
Bitrix\Main\EventResult
```

## Смотрите также

- [Context::setSendingError](../context/set-sending-error.md)
- [Mail::sendResult](../mail/send-result.md)
- [Sender::getCustomSmtp](get-custom-smtp.md)
