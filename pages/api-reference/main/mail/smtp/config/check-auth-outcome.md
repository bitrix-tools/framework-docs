---
title: Получить результат проверки авторизации Config::checkAuthOutcome
description: Метод Config::checkAuthOutcome проверяет авторизацию на SMTP-сервере за ограниченное время и возвращает результат перечисления AuthCheckResult.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::checkAuthOutcome` проверяет авторизацию на SMTP-сервере и возвращает результат перечисления `Bitrix\Main\Mail\Smtp\AuthCheckResult`. Исключений метод не бросает.

Сигнатура метода в классе `Bitrix\Main\Mail\Smtp\Config`:

```php
public function checkAuthOutcome(int $timeoutSeconds = 2): AuthCheckResult
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| timeoutSeconds | `int` | Бюджет сетевого обмена в секундах. Разрешение имени через DNS может занять больше времени. По умолчанию — `2` |

## Возвращаемое значение

Метод возвращает одно из значений перечисления `AuthCheckResult`.

| Значение | Когда возвращается |
| --- | --- |
| `Success` | Сервер принял логин и пароль |
| `Failure` | Сервер отклонил авторизацию |
| `Unknown` | Результат проверить не удалось |

## Особенности

Метод возвращает `Unknown` без подключения, если [canCheck](can-check.md) вернул `false`, если в модуле `mail` нет перечисления `AuthOutcome` или метода `authenticateOutcome` у класса `Bitrix\Mail\Smtp`.

Метод возвращает `Unknown`, если адрес сервера недопустим. В облаке к недопустимым относится хост, который разрешается в частный IP-адрес.

При OAuth-авторизации метод передает клиенту токен из свойства пароля, если клиент поддерживает такую передачу.

Любое исключение во время проверки метод перехватывает и возвращает `Unknown`.

Соединение шифруется, если протокол равен `smtps` или если порт равен `465` и протокол не задан значением `smtp`.

## Примеры

Сценарий проверяет авторизацию и разбирает результат перечисления. Код подключается к внешнему SMTP-серверу, поэтому в примере используется адрес `smtp.example.ru`.

```php
<?php
use Bitrix\Main\Mail\Smtp\AuthCheckResult;
use Bitrix\Main\Mail\Smtp\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = new Config([
    'host' => 'smtp.example.ru',
    'port' => 465,
    'protocol' => 'smtps',
    'login' => 'demo@example.ru',
    'password' => 'demo-password',
]);

$outcome = $config->checkAuthOutcome(5);

if ($outcome === AuthCheckResult::Success)
{
    echo 'Сервер принял логин и пароль', PHP_EOL;
}
elseif ($outcome === AuthCheckResult::Failure)
{
    echo 'Сервер отклонил авторизацию', PHP_EOL;
}
else
{
    echo 'Результат проверить не удалось', PHP_EOL;
}
```

## Смотрите также

- [check](check.md)
- [canCheck](can-check.md)
- [getIsOauth](get-is-oauth.md)
