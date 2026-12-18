---
title: Проверить подключение к SMTP-серверу Sender::checkEmail
description: Метод Sender::checkEmail проверяет SMTP-настройки отправителя и подтверждает запись, если подключение прошло успешно.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::checkEmail` подключается к SMTP-серверу отправителя и при успешной проверке подтверждает запись. Метод работает только с неподтвержденной записью, у которой заполнены SMTP-настройки.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
public static
\Bitrix\Main\Mail\Sender::checkEmail(
    array &$fields,
    &$error = null,
    ?\Bitrix\Main\ErrorCollection &$errors = null,
    ?\Bitrix\Main\Mail\Smtp\AuthCheckResult &$observed = null
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fields\* | `array` | Поля отправителя. Используются ключи `EMAIL`, `IS_CONFIRMED`, `OPTIONS['smtp']`, `PARENT_MODULE_ID` и `PARENT_ID` |
| error | `string` | Текст ошибки проверки. Метод заполняет параметр, если проверка не прошла |
| errors | `\Bitrix\Main\ErrorCollection` | Коллекция ошибок проверки. Метод заполняет параметр, если проверка не прошла |
| observed | `\Bitrix\Main\Mail\Smtp\AuthCheckResult` | Наблюдаемый результат проверки подлинности: `Success`, `Failure` или `Unknown` |

## Возвращаемое значение

Метод не возвращает значение. При успешной проверке он записывает в `fields['IS_CONFIRMED']` значение `true`.

## Особенности

Проверка выполняется, только если запись не подтверждена и в `OPTIONS['smtp']` есть настройки. Подтвержденную запись метод не проверяет и к серверу не подключается.

Подключение к серверу выполняет класс `Bitrix\Mail\Smtp`, поэтому проверка возможна только при установленном модуле `mail`. Без модуля метод оставляет запись неподтвержденной, а параметр `observed` получает значение `Unknown`.

Для отправителя почтового ящика модуля `mail` метод требует, чтобы адрес SMTP-сервера был публичным.

## Примеры

**Пример.** У полей нет SMTP-настроек, поэтому метод не подключается к серверу и не подтверждает запись:

```php
<?php
use Bitrix\Main\Mail\Sender;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$fields = [
    'EMAIL' => 'demo@example.ru',
    'OPTIONS' => [],
];
$error = null;
$errors = null;
$observed = null;

Sender::checkEmail($fields, $error, $errors, $observed);

var_dump(isset($fields['IS_CONFIRMED']), $error);
```

Код выведет:

```text
bool(false)
NULL
```

## Смотрите также

- [Sender::add](add.md)
- [Sender::prepareSmtpConfigForSender](prepare-smtp-config-for-sender.md)
