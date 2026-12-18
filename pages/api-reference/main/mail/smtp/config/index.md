---
title: Config — параметры SMTP-сервера
description: Класс Bitrix\Main\Mail\Smtp\Config хранит параметры SMTP-сервера для одной отправки письма. Конфигурацию передают в контекст письма, а методы класса проверяют подключение и авторизацию.
---

{% note info "" %}

**Пространство имен:** `\Bitrix\Main\Mail\Smtp`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Config` хранит параметры SMTP-сервера для одной отправки письма. К ним относятся адрес отправителя, хост, порт, протокол, логин, пароль и признак OAuth-авторизации.

Значения задают сеттерами или массивом в конструкторе. Собранную конфигурацию передают в контекст письма методом [Context::setSmtp](../../context/set-smtp.md), и при отправке ядро читает значения методами [getHost](get-host.md), [getPort](get-port.md), [getLogin](get-login.md) и другими геттерами.

Класс проверяет подключение к серверу. Метод [canCheck](can-check.md) сообщает, доступна ли проверка, [check](check.md) подключается и проверяет авторизацию, [checkAuthOutcome](check-auth-outcome.md) возвращает результат проверки без исключений.

Класс [Sender](../../sender/index.md) собирает конфигурацию из SMTP-настроек отправителя. Его методы [checkEmail](../../sender/check-email.md) и [prepareSmtpConfigForSender](../../sender/prepare-smtp-config-for-sender.md) создают объект `Config` и проверяют по нему подключение.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает конфигурацию из массива параметров | |
| [setFrom](set-from.md) | Задает адрес отправителя | |
| [getFrom](get-from.md) | Возвращает адрес отправителя | |
| [setHost](set-host.md) | Задает хост SMTP-сервера | |
| [getHost](get-host.md) | Возвращает хост SMTP-сервера | |
| [setPort](set-port.md) | Задает порт SMTP-сервера | |
| [getPort](get-port.md) | Возвращает порт SMTP-сервера | |
| [setProtocol](set-protocol.md) | Задает протокол подключения | |
| [getProtocol](get-protocol.md) | Возвращает протокол подключения | |
| [setLogin](set-login.md) | Задает логин для авторизации | |
| [getLogin](get-login.md) | Возвращает логин для авторизации | |
| [setPassword](set-password.md) | Задает пароль или метаданные OAuth-токена | |
| [getPassword](get-password.md) | Возвращает пароль или метаданные OAuth-токена | |
| [setIsOauth](set-is-oauth.md) | Задает признак OAuth-авторизации | |
| [getIsOauth](get-is-oauth.md) | Возвращает признак OAuth-авторизации | |
| [setCloudOAuthRefreshData](set-cloud-oauth-refresh-data.md) | Задает данные для обновления облачного OAuth-токена | |
| [getCloudOAuthRefreshData](get-cloud-oauth-refresh-data.md) | Возвращает данные для обновления облачного OAuth-токена | |
| [canCheck](can-check.md) | Проверяет доступность проверки SMTP-подключения | |
| [check](check.md) | Проверяет подключение к SMTP-серверу и авторизацию | |
| [checkAuthOutcome](check-auth-outcome.md) | Возвращает результат проверки авторизации | |

## Смотрите также

- [Context::setSmtp](../../context/set-smtp.md)
- [Context::getSmtp](../../context/get-smtp.md)
- [Sender — адреса отправителей писем](../../sender/index.md)
