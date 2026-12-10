---
title: Выбрать счетчик по хешу Sequenceable::setNumberHash
description: Метод интерфейса Sequenceable::setNumberHash принимает от нумератора хеш, по которому генератор выбирает счетчик.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Sequenceable::setNumberHash` принимает хеш, по которому генератор выбирает счетчик. Один нумератор ведет по разным хешам независимые счетчики, например для каждой компании.

Нумератор вызывает метод у всех генераторов с интерфейсом `Sequenceable` в [Numerator::getNext](../../../numerator/get-next.md), [previewNextNumber](../../../numerator/preview-next-number.md), [previewNextSequentialNumber](../../../numerator/preview-next-sequential-number.md) и [setNextSequentialNumber](../../../numerator/set-next-sequential-number.md). Метод [Numerator::setHash](../../../numerator/set-hash.md) вызывает `setNumberHash`, только если получил объект [Hashable](../../../hashable/index.md), и передает его хеш.

Сигнатура метода в интерфейсе `Bitrix\Main\Numerator\Generator\Contract\Sequenceable`:

```php
public function setNumberHash($numberHash);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| numberHash\* | `string\|int\|null` | Задает хеш счетчика. Нумератор передает `null`, если хеш не передали в метод нумератора |

## Возвращаемое значение

Нумератор не использует возвращаемое значение. Реализация `SequentNumberGenerator` ничего не возвращает.

## Особенности

Нумератор вызывает метод каждый раз, когда обращается к счетчику, даже если хеш не передали. Реализация [SequentNumberGenerator::setNumberHash](../../sequent-number-generator/set-number-hash.md) запоминает только первый хеш и действует так:

- пропускает значения, кроме строки и целого числа, в том числе `null`,
- оставляет первый хеш до конца работы с этим объектом нумератора, в том числе хеш объекта [Hashable](../../../hashable/index.md) из `Numerator::load`,
- задает хешем идентификатор нумератора, если генератор обратился к счетчику без хеша. После этого другие хеши метод пропускает,
- задает хешем идентификатор нумератора при загрузке, если включена сквозная нумерация `isDirectNumeration`. Хеши из методов нумератора тогда не действуют.

## Примеры

**Пример.** Код выдает два номера с разными хешами. Генератор `SequentNumberGenerator` запоминает первый хеш, поэтому нумератор берет оба номера из счетчика `COMPANY_64`. Нумератор с кодом `vendor_module_doc` создан в примере на странице [Numerator](../../../numerator/index.md):

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::loadByCode('vendor_module_doc');
if ($numerator !== null)
{
    echo $numerator->getNext('COMPANY_64') . PHP_EOL;
    echo $numerator->getNext('COMPANY_65') . PHP_EOL;
}
```

Для счетчика без выданных номеров код выведет `DOC-00001` и `DOC-00002`. Чтобы получить номер из счетчика `COMPANY_65`, загрузите нумератор заново.

## Смотрите также

- [Hashable](../../../hashable/index.md)
- [Numerator::setHash](../../../numerator/set-hash.md)
- [Использовать хеш](../../../../../../advanced/numerator.md#hash)
