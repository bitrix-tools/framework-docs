---
title: Задать конфигурацию обратного вызова Context::setCallback
description: Метод Context::setCallback записывает конфигурацию обратного вызова, по которой почтовый сервис сообщает о доставке письма.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::setCallback` записывает конфигурацию обратного вызова. Конфигурацию создают объектом [`Callback\Config`](../callback/config/index.md) с идентификатором модуля, типом и идентификатором объекта.

Сигнатура метода в классе `Bitrix\Main\Mail\Context`:

```php
public function setCallback(Callback\Config $config)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| config\* | `Callback\Config` | Конфигурация обратного вызова с модулем, типом и идентификатором объекта |

## Возвращаемое значение

Метод возвращает объект `Context`, поэтому вызов можно продолжить другим методом.

## Особенности

Конфигурацию обратного вызова модуль `sender` заполняет в облачном Битрикс24. В конфигурацию он записывает идентификатор получателя, по которому сервис возвращает результат доставки.

## Примеры

**Пример.** Код задает конфигурацию обратного вызова для модуля `demo` и выводит ее идентификатор:

```php
<?php
use Bitrix\Main\Mail\Callback;
use Bitrix\Main\Mail\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$callback = (new Callback\Config())
    ->setModuleId('demo')
    ->setEntityType('rcpt')
    ->setEntityId('42');

$context = (new Context())->setCallback($callback);

echo $context->getCallback()->getModuleId() . PHP_EOL;
echo $context->getCallback()->getId() . PHP_EOL;
```

Код выведет:

```text
demo
ZGVtby9yY3B0LzQy
```

## Смотрите также

- [Context::getCallback](get-callback.md)
