---
title: Получить SMTP-настройки отправителя Sender::getCustomSmtp
description: Метод Sender::getCustomSmtp возвращает объект настроек SMTP-сервера для адреса письма или для идентичности отправителя.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::getCustomSmtp` возвращает настройки SMTP-сервера записи, выбранной для адреса письма или для идентичности отправителя. Эти настройки обработчик [applyCustomSmtp](apply-custom-smtp.md) подставляет в контекст письма.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
public static
\Bitrix\Main\Mail\Sender::getCustomSmtp(
    $email,
    ?\Bitrix\Main\Mail\Sender\Identity $identity = null
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| email\* | `string` | Адрес письма. Принимается значение любого типа, нестроковое значение равнозначно пустому |
| identity | `\Bitrix\Main\Mail\Sender\Identity` | Идентичность отправителя. Если она передана, адрес используется как запасной вариант выбора |

## Возвращаемое значение

Метод возвращает объект [`Bitrix\Main\Mail\Smtp\Config`](../smtp/config/index.md) или `false`, если запись не нашлась или у нее нет SMTP-настроек.

## Особенности

Запись выбирает [resolveSenderId](resolve-sender-id.md) по идентичности, а без нее — по адресу письма. Настройки выбранной записи кешируются на 30 дней.

Пароль из записи расшифровывается при чтении. Для OAuth-настройки метод подставляет токен доступа, а без действующего токена возвращает `null`.

Метод запоминает последний выбор внутри класса. Этот выбор использует [applyCustomSmtp](apply-custom-smtp.md), чтобы отметить письмо как отправленное через SMTP-сервер почтового ящика.

## Примеры

**Пример.** Метод возвращает настройки SMTP-сервера записи и адрес отправителя из них:

```php
<?php
use Bitrix\Main\Mail\Sender;
use Bitrix\Main\Mail\Smtp\Config;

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

    $config = Sender::getCustomSmtp('demo@example.ru');

    var_dump($config instanceof Config, $config->getFrom());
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
string(15) "demo@example.ru"
```

## Смотрите также

- [Sender::applyCustomSmtp](apply-custom-smtp.md)
- [Sender::resolveSenderId](resolve-sender-id.md)
