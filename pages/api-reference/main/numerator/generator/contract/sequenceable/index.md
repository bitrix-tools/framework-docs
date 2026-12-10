---
title: Sequenceable — интерфейс генератора со счетчиком
description: Интерфейс Bitrix\Main\Numerator\Generator\Contract\Sequenceable реализует генератор, который ведет счетчик номеров нумератора в базе данных.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Numerator\Generator\Contract`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `Sequenceable` реализует генератор, который ведет счетчик номеров нумератора. В ядре интерфейс реализует только [SequentNumberGenerator](../../sequent-number-generator/index.md) — генератор слова `{NUMBER}`.

Нумератор находит генератор со счетчиком по интерфейсу. Методы [Numerator](../../../numerator/index.md) вызывают методы интерфейса, когда передают генератору хеш, показывают или меняют следующее значение счетчика. Если в шаблоне нет слова такого генератора, у нумератора нет счетчика.

## Методы интерфейса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getNextNumber](get-next-number.md) | Возвращает следующее значение счетчика | |
| [setNextNumber](set-next-number.md) | Задает следующее значение счетчика | |
| [setNumberHash](set-number-hash.md) | Принимает хеш, по которому генератор выбирает счетчик | |

## Как нумератор вызывает методы {#numerator-calls}

Метод [Numerator::hasSequentialNumber](../../../numerator/has-sequential-number.md) возвращает `true`, если у нумератора есть генератор с интерфейсом `Sequenceable`. Методы интерфейса нумератор вызывает в таких случаях:

- [Numerator::previewNextSequentialNumber](../../../numerator/preview-next-sequential-number.md) вызывает `getNextNumber` у первого такого генератора,
- [Numerator::setNextSequentialNumber](../../../numerator/set-next-sequential-number.md) вызывает `setNextNumber` у первого такого генератора,
- [Numerator::getNext](../../../numerator/get-next.md), [previewNextNumber](../../../numerator/preview-next-number.md), [previewNextSequentialNumber](../../../numerator/preview-next-sequential-number.md) и [setNextSequentialNumber](../../../numerator/set-next-sequential-number.md) вызывают `setNumberHash` у всех таких генераторов,
- [Numerator::setHash](../../../numerator/set-hash.md) получает объект [Hashable](../../../hashable/index.md) и передает его хеш в `setNumberHash` всех таких генераторов.

При загрузке нумератора генератор с интерфейсом `Sequenceable` получает в настройках ключ `numeratorId` с идентификатором нумератора. Генератор принимает настройки методом `setConfig`, если реализует интерфейс [UserConfigurable](../user-configurable/index.md).

## Примеры

**Пример.** Код проверяет, что у нумератора есть генератор со счетчиком, и выводит следующее значение счетчика. Нумератор с кодом `vendor_module_doc` создан в примере на странице [Numerator](../../../numerator/index.md):

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::loadByCode('vendor_module_doc');
if ($numerator !== null && $numerator->hasSequentialNumber())
{
    var_dump($numerator->previewNextSequentialNumber());
}
```

Для нового нумератора код выведет `int(1)`.

## Смотрите также

- [SequentNumberGenerator](../../sequent-number-generator/index.md)
- [Numerator](../../../numerator/index.md)
- [Изменить следующий номер](../../../../../../advanced/numerator.md#set-next-number)
