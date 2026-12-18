---
title: Определить запись отправителя Sender::resolveSenderId
description: Метод Sender::resolveSenderId возвращает идентификатор записи, через которую уходит письмо, по идентичности отправителя или по адресу письма.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::resolveSenderId` определяет, через какую запись отправителя уходит письмо. Идентичность отправителя он превращает в идентификатор записи, а без идентичности выбирает запись по адресу письма.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
int public static
\Bitrix\Main\Mail\Sender::resolveSenderId(
    ?\Bitrix\Main\Mail\Sender\Identity $identity,
    ?string $email
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| identity | `\Bitrix\Main\Mail\Sender\Identity` | Идентичность отправителя. При `null` метод выбирает запись по адресу письма |
| email | `string` | Адрес письма. Используется, когда идентичность не передана |

## Возвращаемое значение

Метод возвращает идентификатор записи. Значение `0` означает, что подходящей записи нет.

## Особенности

Идентичность с ссылкой на ящик метод проверяет раньше ссылки на запись. Если запись ящика не нашлась, он переходит к записи из идентичности.

Идентичность без ссылок метод не разбирает, вместо нее он получает выбор по адресу письма.

Результат кешируется. Выбор по идентичности хранится 60 секунд, выбор по адресу — 300 секунд. На время запроса результат дополнительно запоминается в статическом кеше по паре «идентичность и адрес».

Пригодной считается подтвержденная запись с SMTP-сервером и без признака зашифрованного пароля. Если адресу подходят несколько записей, выбирается публичная запись, а при их отсутствии — запись с наименьшим идентификатором.

## Примеры

**Пример.** Метод находит запись по адресу и по идентичности отправителя:

```php
<?php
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

    $byEmail = Sender::resolveSenderId(null, 'demo@example.ru');
    $byIdentity = Sender::resolveSenderId(Identity::fromSender($senderId), 'other@example.ru');

    var_dump($byEmail === $senderId, $byIdentity === $senderId);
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
bool(true)
bool(true)
```

## Смотрите также

- [Sender::getCustomSmtp](get-custom-smtp.md)
- [Sender::clearIdentitySenderCache](clear-identity-sender-cache.md)
