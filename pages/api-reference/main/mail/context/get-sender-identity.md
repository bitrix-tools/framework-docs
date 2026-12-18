---
title: Получить отправителя письма Context::getSenderIdentity
description: Метод Context::getSenderIdentity возвращает отправителя письма или null, если отправителя не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::getSenderIdentity` возвращает отправителя, от имени которого уходит письмо. Если отправителя не задавали, метод возвращает `null`.

Сигнатура метода в классе `Bitrix\Main\Mail\Context`:

```php
public function getSenderIdentity(): ?Sender\Identity
```

## Возвращаемое значение

Метод возвращает объект `Sender\Identity` или `null`. Значение берется из свойства `senderIdentity`, которое записывает [setSenderIdentity](set-sender-identity.md).

## Примеры

**Пример.** Код проверяет отправителя нового контекста, затем задает его по почтовому ящику:

```php
<?php
use Bitrix\Main\Mail\Context;
use Bitrix\Main\Mail\Sender\Identity;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$context = new Context();
var_dump($context->getSenderIdentity());

$context->setSenderIdentity(Identity::fromMailbox(7, 'mail'));
$identity = $context->getSenderIdentity();

echo $identity->mailboxParentId . PHP_EOL;
echo $identity->mailboxModuleId . PHP_EOL;
```

Код выведет:

```text
NULL
7
mail
```

## Смотрите также

- [Context::setSenderIdentity](set-sender-identity.md)
