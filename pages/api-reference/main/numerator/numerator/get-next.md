---
title: Получить следующий номер Numerator::getNext
description: Метод Numerator::getNext возвращает номер по шаблону нумератора и увеличивает счетчик, если в шаблоне есть слово {NUMBER}.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Numerator::getNext` возвращает следующий номер по шаблону нумератора. Если в шаблоне есть слово `{NUMBER}`, метод увеличивает счетчик в базе данных. Чтобы посмотреть номер, не меняя счетчик, используйте [previewNextNumber](preview-next-number.md).

Сигнатура метода в классе `Bitrix\Main\Numerator\Numerator`:

```php
public function getNext($hash = null)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| hash | `string\|int` | Задает хеш счетчика, например идентификатор компании. У каждого хеша свой счетчик. По умолчанию — `null`, нумератор ведет один счетчик |

## Возвращаемое значение

Метод возвращает строку с номером. Для пустого нумератора из [create](create.md) без конфигурации метод возвращает `null`.

## Особенности

- Объект нумератора выбирает счетчик один раз — по первому хешу из [load](load.md), [setHash](set-hash.md), этого метода, [previewNextNumber](preview-next-number.md), [previewNextSequentialNumber](preview-next-sequential-number.md) или [setNextSequentialNumber](set-next-sequential-number.md). Следующие хеши этот объект пропускает. Чтобы выдать номер для другого хеша, загрузите нумератор заново.
- Если в конфигурации генератора `SequentNumberGenerator` задано `isDirectNumeration = true`, метод не учитывает хеш.
- Одновременные вызовы для одного счетчика получают разные номера. Исключение — счетчик со значением `0`, например при `start = 0`. Одновременные вызовы с ним могут получить одинаковый номер.

## Примеры

**Пример.** Код выдает два номера нумератора с кодом `vendor_module_doc`. Нумератор создан в примере на странице [Numerator](index.md):

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::loadByCode('vendor_module_doc');
if ($numerator !== null)
{
    echo $numerator->getNext() . PHP_EOL;
    echo $numerator->getNext() . PHP_EOL;
}
```

Для нового нумератора код выведет `DOC-00001` и `DOC-00002`.

**Пример.** Код выдает номер для отдельного счетчика компании. У хеша `COMPANY_64` нумерация начинается заново:

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::loadByCode('vendor_module_doc');
if ($numerator !== null)
{
    echo $numerator->getNext('COMPANY_64');
}
```

При первом вызове для этого хеша код выведет `DOC-00001`.

## Смотрите также

- [Numerator::previewNextNumber](preview-next-number.md)
- [Numerator::setHash](set-hash.md)
- [Использовать хеш](../../../../advanced/numerator.md#hash)
