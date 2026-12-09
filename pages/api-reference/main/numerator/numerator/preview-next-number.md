---
title: Посмотреть следующий номер Numerator::previewNextNumber
description: Метод Numerator::previewNextNumber возвращает следующий номер по шаблону и не меняет счетчик нумератора.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Numerator::previewNextNumber` возвращает номер, который выдаст следующий вызов [getNext](get-next.md), но не меняет счетчик. Метод подходит для предпросмотра номера в форме.

Сигнатура метода в классе `Bitrix\Main\Numerator\Numerator`:

```php
public function previewNextNumber($hash = null)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| hash | `string\|int` | Задает хеш счетчика, как в методе [getNext](get-next.md). По умолчанию — `null` |

## Возвращаемое значение

Метод возвращает строку с номером.

## Особенности

- Значение `{RANDOM}` в предпросмотре не совпадет с номером, который потом выдаст `getNext`.
- Хеш, переданный в метод, выбирает счетчик объекта так же, как в `getNext`. Следующие хеши этот объект пропускает.

## Примеры

**Пример.** Код выводит следующий номер нумератора с кодом `vendor_module_doc` и затем выдает номер. Нумератор создан в примере на странице [Numerator](index.md):

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::loadByCode('vendor_module_doc');
if ($numerator !== null)
{
    echo $numerator->previewNextNumber() . PHP_EOL;
    echo $numerator->getNext() . PHP_EOL;
}
```

Для нового нумератора код выведет `DOC-00001` дважды, потому что предпросмотр не меняет счетчик.

## Смотрите также

- [Numerator::getNext](get-next.md)
- [Numerator::previewNextSequentialNumber](preview-next-sequential-number.md)
