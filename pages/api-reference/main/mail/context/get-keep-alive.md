---
title: Получить режим постоянного соединения Context::getKeepAlive
description: Метод Context::getKeepAlive возвращает режим постоянного SMTP-соединения или null, если режим не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::getKeepAlive` возвращает режим постоянного SMTP-соединения. Если режим не задавали, метод возвращает `null`.

Сигнатура метода в классе `Bitrix\Main\Mail\Context`:

```php
public function getKeepAlive(): ?string
```

## Возвращаемое значение

Метод возвращает строку с режимом или `null`. Значение берется из свойства `keepAlive`, которое записывает [setKeepAlive](set-keep-alive.md).

## Особенности

Режим читает `Smtp\Mailer`, когда создает отправитель. Что делает каждый режим, описано на странице [Context::setKeepAlive](set-keep-alive.md).

## Примеры

**Пример.** Код выводит режим нового контекста, затем задает режим `KEEP_ALIVE_OPTIONAL`:

```php
<?php
use Bitrix\Main\Mail\Context;
use Bitrix\Main\Mail\Smtp\Mailer;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$context = new Context();
var_dump($context->getKeepAlive());

$context->setKeepAlive(Mailer::KEEP_ALIVE_OPTIONAL);
echo $context->getKeepAlive() . PHP_EOL;
```

Код выведет:

```text
NULL
keep_alive_optional
```

## Смотрите также

- [Context::setKeepAlive](set-keep-alive.md)
