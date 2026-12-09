---
title: Посмотреть следующее значение счетчика SequentNumberGenerator::getNextNumber
description: Метод SequentNumberGenerator::getNextNumber возвращает следующее значение счетчика нумератора и не меняет счетчик.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SequentNumberGenerator::getNextNumber` возвращает следующее значение счетчика нумератора. Счетчик метод не меняет. В коде модуля используйте [Numerator::previewNextSequentialNumber](../../numerator/preview-next-sequential-number.md). Он вызывает этот метод у генератора загруженного нумератора.

Сигнатура метода в классе `Bitrix\Main\Numerator\Generator\SequentNumberGenerator`:

```php
public function getNextNumber($numeratorId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| numeratorId\* | `int` | Задает идентификатор нумератора |

## Возвращаемое значение

- Значение счетчика из базы данных.
- Значение `start`, если номер для этого счетчика еще не выдавался.
- `null`, если `numeratorId` пустой.

## Особенности

Метод выбирает счетчик по хешу из [setNumberHash](set-number-hash.md). Если хеш не задан, метод задает хешем идентификатор нумератора и берет общий счетчик нумератора. После этого другой хеш генератору задать нельзя.

## Примеры

**Пример.** Код получает следующее значение счетчика нумератора с кодом `vendor_module_doc` через генератор. Нумератор создан в примере на странице [Numerator](../../numerator/index.md):

```php
<?php
use Bitrix\Main\Numerator\Generator\SequentNumberGenerator;
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::loadByCode('vendor_module_doc');
if ($numerator !== null)
{
    $generator = new SequentNumberGenerator();
    $generator->setConfig($numerator->getConfig()[SequentNumberGenerator::getType()]);

    var_dump($generator->getNextNumber($numerator->getId()));
}
```

Для нового нумератора код выведет `int(1)`.

## Смотрите также

- [SequentNumberGenerator::setNextNumber](set-next-number.md)
- [Numerator::previewNextSequentialNumber](../../numerator/preview-next-sequential-number.md)
