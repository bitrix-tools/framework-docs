---
title: Context — контекст отправки письма
description: Класс Bitrix\Main\Mail\Context хранит настройки одной отправки письма — категорию, приоритет, SMTP-конфигурацию, режим соединения, отправителя и ошибку отправки.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Mail`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Context` собирает настройки одной отправки письма. Объект передают в [Mail](../mail/index.md) ключом `CONTEXT` в массиве параметров, дальше ядро передает его в функцию `bxmail`, а та — в SMTP-отправку `Smtp\Mailer`.

Контекст нужен, когда письмо отправляют не с настройками сайта по умолчанию, а со своей SMTP-конфигурацией, своим отправителем или особым приоритетом. Если отправитель контекст не передал, функция `bxmail` создает пустой объект сама.

Класс не хранит параметры SMTP-сервера. Их хранит [`Smtp\Config`](../smtp/config/index.md), а `Context` держит ссылку на готовую конфигурацию вместе с остальными настройками отправки.

## Константы

| Константа | Значение | Описание |
| --- | --- | --- |
| `CAT_EXTERNAL` | `1` | Категория внешнего письма |
| `PRIORITY_HIGH` | `1` | Высокий приоритет сообщения |
| `PRIORITY_NORMAL` | `2` | Обычный приоритет сообщения |
| `PRIORITY_LOW` | `3` | Низкий приоритет сообщения |

Значения `CAT_EXTERNAL` и `PRIORITY_HIGH` совпадают, но относятся к разным свойствам: категорию задает [setCategory](set-category.md), приоритет — [setPriority](set-priority.md). Модули `sender`, `crm` и `bizproc` в своих сценариях ставят `CAT_EXTERNAL` и `PRIORITY_LOW`.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает контекст и заполняет свойства из массива параметров | |
| [setCategory](set-category.md) | Задает категорию письма | |
| [getCategory](get-category.md) | Возвращает категорию письма | |
| [setSmtp](set-smtp.md) | Задает SMTP-конфигурацию отправки | |
| [getSmtp](get-smtp.md) | Возвращает SMTP-конфигурацию отправки | |
| [setPriority](set-priority.md) | Задает приоритет сообщения | |
| [getPriority](get-priority.md) | Возвращает приоритет сообщения | |
| [setCallback](set-callback.md) | Задает конфигурацию обратного вызова | |
| [getCallback](get-callback.md) | Возвращает конфигурацию обратного вызова | |
| [getKeepAlive](get-keep-alive.md) | Возвращает режим постоянного соединения | |
| [setKeepAlive](set-keep-alive.md) | Задает режим постоянного соединения | |
| [setSenderIdentity](set-sender-identity.md) | Задает отправителя письма | |
| [getSenderIdentity](get-sender-identity.md) | Возвращает отправителя письма | |
| [setAutomaticCustomSmtpEnabled](set-automatic-custom-smtp-enabled.md) | Включает или выключает автоматический выбор SMTP | |
| [getAutomaticCustomSmtpEnabled](get-automatic-custom-smtp-enabled.md) | Возвращает настройку автоматического выбора SMTP | |
| [setSendingError](set-sending-error.md) | Записывает ошибку отправки | |
| [getSendingError](get-sending-error.md) | Возвращает ошибку отправки | |

## Примеры

**Пример.** Код создает контекст из массива параметров, задает SMTP-конфигурацию и выводит настройки:

```php
<?php
use Bitrix\Main\Mail\Context;
use Bitrix\Main\Mail\Smtp;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$context = new Context([
    'Category' => Context::CAT_EXTERNAL,
    'Priority' => Context::PRIORITY_LOW,
]);
$context->setSmtp(
    (new Smtp\Config())
        ->setHost('smtp.example.ru')
        ->setPort(465)
        ->setProtocol('smtps')
        ->setLogin('demo@example.ru')
        ->setPassword('demo-password')
        ->setFrom('demo@example.ru')
);

echo $context->getCategory() . PHP_EOL;
echo $context->getPriority() . PHP_EOL;
echo $context->getSmtp()->getHost() . PHP_EOL;
```

Код выведет:

```text
1
3
smtp.example.ru
```

## Смотрите также

- [Address](../address/index.md)
- [EventMessageCompiler](../event-message-compiler/index.md)
