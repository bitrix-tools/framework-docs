---
title: Принять настройки генератора UserConfigurable::setConfig
description: Метод интерфейса UserConfigurable::setConfig принимает настройки генератора из конфигурации нумератора.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserConfigurable::setConfig` принимает настройки генератора и записывает их в свойства генератора. Нумератор вызывает метод в [Numerator::setConfig](../../../numerator/set-config.md) после того как метод [validateConfig](validate-config.md) проверил конфигурацию.

Сигнатура метода в интерфейсе `Bitrix\Main\Numerator\Generator\Contract\UserConfigurable`:

```php
public function setConfig($config);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| config\* | `array\|null` | Задает настройки генератора. Нумератор передает массив из своей конфигурации под ключом `getType()` генератора. Если такого ключа нет, нумератор передает `null` |

## Возвращаемое значение

Нумератор не использует возвращаемое значение. Реализации в ядре ничего не возвращают.

## Особенности

Нумератор не вызывает `setConfig` ни у одного генератора, если `validateConfig` хотя бы одного генератора вернул ошибку.

Реализации в ядре задают значения по умолчанию для настроек, которых нет в массиве, и для всех настроек, если передан `null`:

| Реализация | Настройки |
| --- | --- |
| [SequentNumberGenerator::setConfig](../../sequent-number-generator/set-config.md) | `start`, `step`, `length`, `padString`, `periodicBy`, `timezone`, `isDirectNumeration` |
| [RandomNumberGenerator::setConfig](../../random-number-generator/set-config.md) | `length` |
| [PrefixNumberGenerator::setConfig](../../prefix-number-generator/set-config.md) | `prefix` |

## Примеры

**Пример.** Код задает нумератору шаблон `{PREFIX}-{RANDOM}` с настройками только для `RandomNumberGenerator` и выводит настройки обоих генераторов:

```php
<?php
use Bitrix\Main\Numerator\Generator\PrefixNumberGenerator;
use Bitrix\Main\Numerator\Generator\RandomNumberGenerator;
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::create();
$result = $numerator->setConfig([
    Numerator::getType() => [
        'name' => 'Нумератор актов',
        'template' => '{PREFIX}-{RANDOM}',
        'type' => 'VENDOR_MODULE_DOC',
    ],
    RandomNumberGenerator::getType() => [
        'length' => 8,
    ],
]);

if ($result->isSuccess())
{
    $config = $numerator->getConfig();
    print_r($config[RandomNumberGenerator::getType()]);
    print_r($config[PrefixNumberGenerator::getType()]);
}
```

Генератор `PrefixNumberGenerator` получил `null` и задал пустой префикс. Код выведет:

```text
Array
(
    [length] => 8
)
Array
(
    [prefix] =>
)
```

## Смотрите также

- [UserConfigurable::validateConfig](validate-config.md)
- [UserConfigurable::getConfig](get-config.md)
- [Numerator::setConfig](../../../numerator/set-config.md)
