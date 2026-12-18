---
title: Проверить подключение и авторизацию Config::check
description: Метод Config::check подключается к SMTP-серверу и проверяет авторизацию. Причина отказа возвращается в параметрах error и errors.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::check` подключается к SMTP-серверу и проверяет авторизацию с логином и паролем из конфигурации. Его вызывает класс `Bitrix\Main\Mail\Sender`, когда подтверждает отправителя.

Сигнатура метода в классе `Bitrix\Main\Mail\Smtp\Config`:

```php
\Bitrix\Main\Mail\Smtp\Config::check(
    &$error = null,
    ?\Bitrix\Main\ErrorCollection &$errors = null,
    ?\Bitrix\Main\Mail\Smtp\AuthCheckResult &$observed = null
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| error | `string` | Текст ошибки. Метод заполняет параметр, если подключение или авторизация не прошли |
| errors | `\Bitrix\Main\ErrorCollection` | Коллекция ошибок сервера. Метод заполняет параметр, если подключение или авторизация не прошли |
| observed | `\Bitrix\Main\Mail\Smtp\AuthCheckResult` | Наблюдаемый результат проверки подлинности: `Success`, `Failure` или `Unknown` |

## Возвращаемое значение

Метод возвращает `null`, если проверка недоступна и к серверу не подключались.

Метод возвращает `false`, если подключение не удалось или сервер отклонил авторизацию. Причина остается в параметрах `error` и `errors`.

Метод возвращает `true`, если сервер принял логин и пароль.

## Особенности

В начале вызова метод обнуляет `error`, `errors` и записывает в `observed` значение `Unknown`.

Проверка доступна, только если [canCheck](can-check.md) вернул `true`. Без модуля `mail` метод возвращает `null` и к серверу не подключается.

Недопустимый адрес сервера метод отклоняет до подключения. В параметр `error` записывается текст `SMTP server address is invalid`, в `errors` — та же ошибка, метод возвращает `false`.

В облаке метод отклоняет хост, который разрешается в частный IP-адрес.

При отказе авторизации в `errors` попадают ошибки SMTP-клиента, а `error` содержит их текст одной строкой. Если сервер прислал ответ, он добавляется в конец строки в скобках после `SMTP:`.

Значение `observed` уточняется по ответу сервера, если SMTP-клиент умеет его сообщать. Если наблюдение расходится с итогом проверки, метод записывает `Unknown`.

Соединение шифруется, если протокол равен `smtps` или если порт равен `465` и протокол не задан значением `smtp`.

## Примеры

Сценарий проверяет конфигурацию и разбирает результат. Код подключается к внешнему SMTP-серверу, поэтому в примере используется адрес `smtp.example.ru`.

```php
<?php
use Bitrix\Main\Mail\Smtp\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = new Config([
    'from' => 'demo@example.ru',
    'host' => 'smtp.example.ru',
    'port' => 465,
    'protocol' => 'smtps',
    'login' => 'demo@example.ru',
    'password' => 'demo-password',
]);

if (!Config::canCheck())
{
    echo 'Проверка недоступна, не установлен модуль mail', PHP_EOL;
    return;
}

$error = null;
$errors = null;
$observed = null;

$result = $config->check($error, $errors, $observed);

if ($result === null)
{
    echo 'Проверка не выполнялась', PHP_EOL;
}
elseif ($result)
{
    echo 'Авторизация прошла', PHP_EOL;
}
else
{
    echo 'Подключение не удалось, ', $error, PHP_EOL;
}
```

## Смотрите также

- [canCheck](can-check.md)
- [checkAuthOutcome](check-auth-outcome.md)
- [Sender::checkEmail](../../sender/check-email.md)
