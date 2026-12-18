---
title: Задать автоматический выбор SMTP Context::setAutomaticCustomSmtpEnabled
description: Метод Context::setAutomaticCustomSmtpEnabled включает или выключает автоматический подбор SMTP-конфигурации отправителя и возвращает объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::setAutomaticCustomSmtpEnabled` включает или выключает автоматический подбор SMTP-конфигурации отправителя. Значение `false` запрещает подбор.

Сигнатура метода в классе `Bitrix\Main\Mail\Context`:

```php
public function setAutomaticCustomSmtpEnabled(?bool $enabled): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| enabled | `bool`, `null` | `false` выключает автоматический подбор, `true` и `null` оставляют подбор включенным |

## Возвращаемое значение

Метод возвращает объект `Context`, поэтому вызов можно продолжить другим методом.

## Особенности

Подбор выполняет [`Mail\Sender`](../sender/index.md) в обработчике [applyCustomSmtp](../sender/apply-custom-smtp.md) события `OnBeforePhpMail`. Значение `false` останавливает обработчик до поиска конфигурации.

Если автоматический подбор выключен, письмо уходит с конфигурацией из контекста или с настройками сайта.

## Примеры

**Пример.** Код выключает автоматический подбор SMTP и выводит сохраненное значение:

```php
<?php
use Bitrix\Main\Mail\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$context = (new Context())->setAutomaticCustomSmtpEnabled(false);

var_dump($context->getAutomaticCustomSmtpEnabled());
```

Код выведет:

```text
bool(false)
```

## Смотрите также

- [Context::getAutomaticCustomSmtpEnabled](get-automatic-custom-smtp-enabled.md)
- [Context::setSmtp](set-smtp.md)
