---
title: Получить настройку автоматического выбора SMTP Context::getAutomaticCustomSmtpEnabled
description: Метод Context::getAutomaticCustomSmtpEnabled возвращает настройку автоматического подбора SMTP или null, если ее не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::getAutomaticCustomSmtpEnabled` возвращает настройку автоматического подбора SMTP-конфигурации. Если настройку не задавали, метод возвращает `null`.

Сигнатура метода в классе `Bitrix\Main\Mail\Context`:

```php
public function getAutomaticCustomSmtpEnabled(): ?bool
```

## Возвращаемое значение

Метод возвращает `true`, `false` или `null`. Значение берется из свойства `automaticCustomSmtpEnabled`, которое записывает [setAutomaticCustomSmtpEnabled](set-automatic-custom-smtp-enabled.md).

## Особенности

[`Mail\Sender`](../sender/index.md) выключает подбор только при значении `false`. Значения `true` и `null` подбор не выключают.

## Примеры

**Пример.** Код выводит настройку нового контекста, затем выключает подбор:

```php
<?php
use Bitrix\Main\Mail\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$context = new Context();
var_dump($context->getAutomaticCustomSmtpEnabled());

$context->setAutomaticCustomSmtpEnabled(false);
var_dump($context->getAutomaticCustomSmtpEnabled());
```

Код выведет:

```text
NULL
bool(false)
```

## Смотрите также

- [Context::setAutomaticCustomSmtpEnabled](set-automatic-custom-smtp-enabled.md)
