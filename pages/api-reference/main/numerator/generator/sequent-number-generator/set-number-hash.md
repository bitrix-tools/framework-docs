---
title: Выбрать счетчик по хешу SequentNumberGenerator::setNumberHash
description: Метод SequentNumberGenerator::setNumberHash задает хеш, по которому генератор выбирает счетчик нумератора.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SequentNumberGenerator::setNumberHash` задает хеш, по которому генератор выбирает счетчик. Нумератор вызывает метод в [Numerator::getNext](../../numerator/get-next.md), [Numerator::setHash](../../numerator/set-hash.md) и других методах с параметром хеша.

Сигнатура метода в классе `Bitrix\Main\Numerator\Generator\SequentNumberGenerator`:

```php
public function setNumberHash($numberHash)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| numberHash\* | `string\|int` | Задает хеш счетчика. Число метод приводит к строке |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод задает хеш один раз. Если хеш уже задан, метод не меняет его.
- Значения других типов, например `null` или массив, метод пропускает.
- Если генератор обратился к счетчику без хеша, например в [getNextNumber](get-next-number.md), хешем становится идентификатор нумератора. Вызывайте `setNumberHash` до обращения к счетчику.
- При `isDirectNumeration = true` у загруженного нумератора один общий счетчик, и хеш из этого метода не действует.

## Примеры

**Пример.** Код задает хеш дважды. Генератор оставляет первый хеш, и счетчик компании начинается с `start`. Нумератор с кодом `vendor_module_doc` создан в примере на странице [Numerator](../../numerator/index.md):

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
    $generator->setNumberHash('COMPANY_64');
    $generator->setNumberHash('COMPANY_65');

    var_dump($generator->getNextNumber($numerator->getId()));
}
```

Для счетчика без выданных номеров код выведет `int(1)`.

## Смотрите также

- [Numerator::setHash](../../numerator/set-hash.md)
- [Numerator::getNext](../../numerator/get-next.md)
