---
title: Задать следующее значение счетчика SequentNumberGenerator::setNextNumber
description: Метод SequentNumberGenerator::setNextNumber записывает в счетчик нумератора следующее значение с проверкой текущего.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SequentNumberGenerator::setNextNumber` записывает в счетчик нумератора следующее значение. В коде модуля используйте [Numerator::setNextSequentialNumber](../../numerator/set-next-sequential-number.md). Он вызывает этот метод у генератора загруженного нумератора и выбирает счетчик по хешу.

Сигнатура метода в классе `Bitrix\Main\Numerator\Generator\SequentNumberGenerator`:

```php
public function setNextNumber($numeratorId, $newNumber, $whereNumber)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| numeratorId\* | `int` | Задает идентификатор нумератора |
| newNumber\* | `int` | Задает следующее значение счетчика |
| whereNumber\* | `int\|null` | Задает ожидаемое текущее значение счетчика. Счетчик изменится, только если его значение совпадает с переданным. При `null` или `0` счетчик меняется без сравнения |

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Result`. Результат содержит ошибку, если:

- номер для этого счетчика еще ни разу не выдавался,
- значение счетчика не совпало с `whereNumber`,
- в MySQL новое значение совпадает с текущим.

## Особенности

Метод выбирает счетчик по хешу из [setNumberHash](set-number-hash.md). Если хеш не задан и генератор еще не обращался к счетчику, метод не найдет общий счетчик нумератора и вернет ошибку «Последовательный номер еще ни разу не генерировался.». Перед вызовом задайте хеш или вызовите [getNextNumber](get-next-number.md), как в примере ниже.

## Примеры

**Пример.** Нумератор с кодом `vendor_module_doc` уже выдавал номера. Код задает следующее значение счетчика `500` через генератор. Нумератор создан в примере на странице [Numerator](../../numerator/index.md):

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

    $current = $generator->getNextNumber($numerator->getId());
    $result = $generator->setNextNumber($numerator->getId(), 500, $current);

    $updated = $result->isSuccess() ? Numerator::loadByCode('vendor_module_doc') : null;
    if ($updated !== null)
    {
        echo $updated->getNext();
    }
    else
    {
        echo implode(', ', $result->getErrorMessages());
    }
}
```

Код выведет `DOC-00500`.

## Смотрите также

- [SequentNumberGenerator::getNextNumber](get-next-number.md)
- [Numerator::setNextSequentialNumber](../../numerator/set-next-sequential-number.md)
