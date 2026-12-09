---
title: Проверить, есть ли в шаблоне последовательный номер Numerator::hasSequentialNumber
description: Метод Numerator::hasSequentialNumber проверяет, есть ли в шаблоне нумератора слово {NUMBER}.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Numerator::hasSequentialNumber` проверяет, есть ли в шаблоне нумератора слово `{NUMBER}`. Проверьте его перед [setNextSequentialNumber](set-next-sequential-number.md), если шаблон может быть без последовательного номера.

Сигнатура метода в классе `Bitrix\Main\Numerator\Numerator`:

```php
public function hasSequentialNumber()
```

## Возвращаемое значение

Метод возвращает `true`, если в шаблоне есть `{NUMBER}`, иначе `false`. Для объекта без конфигурации метод возвращает `false`.

## Примеры

**Пример.** Код проверяет шаблон нумератора с кодом `vendor_module_doc`. Нумератор создан в примере на странице [Numerator](index.md):

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::loadByCode('vendor_module_doc');
if ($numerator !== null)
{
    var_dump($numerator->hasSequentialNumber());
}
```

Код выведет `bool(true)`, потому что шаблон `DOC-{NUMBER}` содержит последовательный номер.

## Смотрите также

- [Numerator::previewNextSequentialNumber](preview-next-sequential-number.md)
- [Numerator::setNextSequentialNumber](set-next-sequential-number.md)
