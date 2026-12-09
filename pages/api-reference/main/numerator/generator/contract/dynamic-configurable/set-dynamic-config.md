---
title: Принять контекст DynamicConfigurable::setDynamicConfig
description: Метод DynamicConfigurable::setDynamicConfig принимает от нумератора данные объекта, для которого генератор подставляет служебное слово.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DynamicConfigurable::setDynamicConfig` принимает контекст — данные объекта, для которого выдают номер. Генератор запоминает нужные значения и подставляет их в шаблон при вызове `parseTemplate`.

Нумератор вызывает метод у всех своих генераторов с интерфейсом `DynamicConfigurable` в [Numerator::setDynamicConfig](../../../numerator/set-dynamic-config.md) и в [Numerator::load](../../../numerator/load.md). Значение `null` нумератор не передает.

Сигнатура метода в интерфейсе `Bitrix\Main\Numerator\Generator\Contract\DynamicConfigurable`:

```php
public function setDynamicConfig($config);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| config\* | `mixed` | Задает контекст. Формат определяет генератор, например генератор `{ORDER_ID}` модуля `sale` принимает массив с ключом `ORDER_ID` |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Нумератор передает один и тот же контекст всем генераторам. Проверяйте формат в реализации и пропускайте контекст, в котором нет нужного ключа. Такой контекст мог передать код, рассчитанный на другой генератор.

## Примеры

**Пример.** Генератор `DocTypeNumberGenerator` из примера на странице [DynamicConfigurable](index.md) зарегистрирован в нумераторе с кодом `vendor_module_act` и шаблоном `{DOC_TYPE}-{NUMBER}`. Код передает тип документа через нумератор:

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::loadByCode('vendor_module_act');
if ($numerator !== null)
{
    $numerator->setDynamicConfig(['DOC_TYPE' => 'ACT']);
    echo $numerator->getNext();
}
```

При первом вызове код выведет `ACT-1`.

## Смотрите также

- [DynamicConfigurable](index.md)
- [Numerator::setDynamicConfig](../../../numerator/set-dynamic-config.md)
