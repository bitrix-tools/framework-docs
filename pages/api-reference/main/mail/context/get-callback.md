---
title: Получить конфигурацию обратного вызова Context::getCallback
description: Метод Context::getCallback возвращает конфигурацию обратного вызова или null, если ее не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::getCallback` возвращает конфигурацию обратного вызова. Если конфигурацию не задавали, метод возвращает `null`.

Сигнатура метода в классе `Bitrix\Main\Mail\Context`:

```php
public function getCallback()
```

## Возвращаемое значение

Метод возвращает объект [`Callback\Config`](../callback/config/index.md) или `null`. Значение берется из свойства `callback`, которое записывает [setCallback](set-callback.md).

## Примеры

**Пример.** Код проверяет конфигурацию нового контекста, затем задает ее:

```php
<?php
use Bitrix\Main\Mail\Callback;
use Bitrix\Main\Mail\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$context = new Context();
var_dump($context->getCallback());

$context->setCallback(
    (new Callback\Config())->setModuleId('demo')
);

echo $context->getCallback()->getModuleId() . PHP_EOL;
```

Код выведет:

```text
NULL
demo
```

## Смотрите также

- [Context::setCallback](set-callback.md)
