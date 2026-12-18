---
title: Задать отправителя письма Context::setSenderIdentity
description: Метод Context::setSenderIdentity записывает отправителя, от имени которого уходит письмо, и возвращает объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::setSenderIdentity` записывает отправителя, от имени которого уходит письмо. Отправителя создают методами класса `Sender\Identity`, например `fromSender` или `fromMailbox`.

Сигнатура метода в классе `Bitrix\Main\Mail\Context`:

```php
public function setSenderIdentity(?Sender\Identity $identity)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| identity | `Sender\Identity`, `null` | Отправитель с ссылкой на почтовый ящик или на запись отправителя. `null` очищает значение |

## Возвращаемое значение

Метод возвращает объект `Context`, поэтому вызов можно продолжить другим методом.

## Особенности

Отправителя читают `Smtp\Mailer` и [`Mail\Sender`](../sender/index.md). `Smtp\Mailer` берет по нему лимит отправки записи отправителя, `Sender` подбирает по нему пользовательскую SMTP-конфигурацию.

## Примеры

**Пример.** Код задает отправителя по идентификатору записи и выводит его:

```php
<?php
use Bitrix\Main\Mail\Context;
use Bitrix\Main\Mail\Sender\Identity;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$context = (new Context())->setSenderIdentity(Identity::fromSender(42));
$identity = $context->getSenderIdentity();

echo $identity->senderId . PHP_EOL;
var_dump($identity->hasSenderRef());
```

Код выведет:

```text
42
bool(true)
```

## Смотрите также

- [Context::getSenderIdentity](get-sender-identity.md)
