---
title: Передать контекст генераторам Numerator::setDynamicConfig
description: Метод Numerator::setDynamicConfig передает генераторам нумератора данные объекта, для которого выдают номер.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Numerator::setDynamicConfig` передает генераторам контекст — данные объекта, для которого выдают номер. Контекст получают генераторы, которые реализуют интерфейс [DynamicConfigurable](../generator/contract/dynamic-configurable/index.md). Базовые генераторы `main` контекст не используют.

Сигнатура метода в классе `Bitrix\Main\Numerator\Numerator`:

```php
public function setDynamicConfig($dynamicConfig)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| dynamicConfig\* | `mixed` | Задает контекст. Формат определяет генератор, например генератор слова `{ORDER_ID}` модуля `sale` принимает массив с ключом `ORDER_ID` |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Значение `null` метод не передает генераторам.
- Тот же контекст можно передать вторым параметром метода [load](load.md).

## Примеры

**Пример.** Код передает генераторам идентификатор заказа и выдает номер. Нумератор типа `ORDER` с кодом `vendor_module_order` использует в шаблоне служебное слово `{ORDER_ID}` модуля `sale`. Генератор этого слова доступен только нумераторам типа `ORDER`.

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::loadByCode('vendor_module_order');
if ($numerator !== null)
{
    $numerator->setDynamicConfig(['ORDER_ID' => 15]);
    echo $numerator->getNext();
}
```

При первом вызове код выведет `15-1`.

## Смотрите также

- [DynamicConfigurable](../generator/contract/dynamic-configurable/index.md)
- [Numerator::load](load.md)
- [Передать контекст](../../../../advanced/numerator.md#context)
