---
title: Проверить SMTP-настройки Sender::prepareSmtpConfigForSender
description: Метод Sender::prepareSmtpConfigForSender нормализует SMTP-настройки отправителя, проверяет их и при возможности подключается к серверу.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sender::prepareSmtpConfigForSender` приводит SMTP-настройки отправителя к рабочему виду и проверяет их. Его вызывают перед сохранением настроек, чтобы не записать неполную конфигурацию.

Сигнатура метода в классе `Bitrix\Main\Mail\Sender`:

```php
\Bitrix\Main\Result public static
\Bitrix\Main\Mail\Sender::prepareSmtpConfigForSender(
    array &$smtp,
    ?\Bitrix\Main\Mail\Smtp\AuthCheckResult &$observed = null
);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| smtp\* | `array` | Настройки SMTP-сервера. Метод заменяет массив нормализованными полями `server`, `port`, `protocol`, `login`, `password`, `isOauth`, `limit` |
| observed | `\Bitrix\Main\Mail\Smtp\AuthCheckResult` | Наблюдаемый результат проверки подлинности: `Success`, `Failure` или `Unknown` |

## Возвращаемое значение

Метод возвращает объект `\Bitrix\Main\Result`. Ошибки в объекте означают, что настройки неполные или неверные.

## Особенности

Протокол метод определяет сам. Значение `smtps` в поле `protocol` или флаг `ssl` со значением `Y` дают протокол `smtps`, иначе протокол `smtp`.

Адрес сервера метод приводит к нижнему регистру и обрезает пробелы. Допустимы IP-адрес или доменное имя. Порт должен быть целым числом от 1 до 65535, логин и пароль не могут быть пустыми.

Пароль, который начинается с символа `^`, метод отклоняет.

Подключение к SMTP-серверу выполняется, только когда оно доступно, для него нужен модуль `mail`. Ошибки подключения добавляются в тот же результат.

## Примеры

**Пример.** Метод определяет протокол по флагу `ssl`, а затем отклоняет недопустимый адрес сервера:

```php
<?php
use Bitrix\Main\Mail\Sender;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$smtp = [
    'server' => 'demo',
    'port' => 25,
    'login' => 'demo@example.ru',
    'password' => 'demo-password',
    'ssl' => 'Y',
];

$result = Sender::prepareSmtpConfigForSender($smtp);

echo $smtp['protocol'], PHP_EOL;
print_r($result->getErrorMessages());
```

Код выведет:

```text
smtps
Array
(
    [0] => Недопустимый адрес SMTP-сервера
)
```

## Смотрите также

- [Sender::checkEmail](check-email.md)
- [Sender::updateSender](update-sender.md)
