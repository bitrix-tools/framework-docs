---
title: Получить идентификатор обратного вызова Config::getId
description: Метод Config::getId возвращает идентификатор обратного вызова, который собирается из модуля, типа и идентификатора объекта и кешируется до следующего вызова сеттера.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::getId` возвращает идентификатор обратного вызова. Метод собирает его методом [generateId](generate-id.md) из модуля, типа и идентификатора объекта.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Config`:

```php
public function getId()
```

## Возвращаемое значение

Метод возвращает строку, которую `generateId` получает кодированием `base64` строки вида `модуль/тип/идентификатор объекта`.

## Особенности

Метод сохраняет вычисленное значение в свойстве `id` и при следующем вызове возвращает его без пересчета. Сеттеры [setModuleId](set-module-id.md), [setEntityType](set-entity-type.md) и [setEntityId](set-entity-id.md) сбрасывают сохраненное значение, и следующий вызов собирает идентификатор заново.

## Примеры

**Пример.** Код собирает идентификатор дважды, между вызовами меняет идентификатор объекта:

```php
<?php
use Bitrix\Main\Mail\Callback\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = (new Config())
    ->setModuleId('sender')
    ->setEntityType('demo_letter')
    ->setEntityId('42');

echo $config->getId() . PHP_EOL;

$config->setEntityId('43');
echo $config->getId() . PHP_EOL;
```

Код выведет:

```text
c2VuZGVyL2RlbW9fbGV0dGVyLzQy
c2VuZGVyL2RlbW9fbGV0dGVyLzQz
```

## Смотрите также

- [Config::generateId](generate-id.md)
- [Config::getSignature](get-signature.md)
- [Config::unpackId](unpack-id.md)
