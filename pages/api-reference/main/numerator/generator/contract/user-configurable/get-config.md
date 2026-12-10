---
title: Получить настройки генератора UserConfigurable::getConfig
description: Метод интерфейса UserConfigurable::getConfig возвращает настройки генератора, которые нумератор сохраняет в базу данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserConfigurable::getConfig` возвращает настройки генератора. Нумератор вызывает метод в [Numerator::getConfig](../../../numerator/get-config.md) и [Numerator::save](../../../numerator/save.md). Результат нумератор записывает под ключом `getType()` генератора.

При загрузке нумератор передает сохраненный массив обратно в [setConfig](set-config.md). Поэтому метод `getConfig` должен вернуть все настройки, которые генератор принимает в `setConfig`.

Сигнатура метода в интерфейсе `Bitrix\Main\Numerator\Generator\Contract\UserConfigurable`:

```php
public function getConfig();
```

## Возвращаемое значение

Метод возвращает массив с текущими настройками генератора. Ключ массива — имя настройки.

| Реализация | Ключи массива |
| --- | --- |
| [SequentNumberGenerator::getConfig](../../sequent-number-generator/get-config.md) | `start`, `step`, `length`, `padString`, `periodicBy`, `timezone`, `isDirectNumeration` |
| [RandomNumberGenerator::getConfig](../../random-number-generator/get-config.md) | `length` |
| [PrefixNumberGenerator::getConfig](../../prefix-number-generator/get-config.md) | `prefix` |

## Особенности

Генераторы без интерфейса `UserConfigurable` в конфигурацию нумератора не попадают. Нумератор не сохраняет их настройки.

## Примеры

**Пример.** Код задает нумератору шаблон со словами генераторов `DateNumberGenerator` и `RandomNumberGenerator` и выводит ключи конфигурации:

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::create();
$result = $numerator->setConfig([
    Numerator::getType() => [
        'name' => 'Нумератор накладных',
        'template' => '{YEAR}{MONTH}-{RANDOM}',
        'type' => 'VENDOR_MODULE_DOC',
    ],
]);

if ($result->isSuccess())
{
    print_r(array_keys($numerator->getConfig()));
}
```

Генератор `DateNumberGenerator` не реализует интерфейс, и его ключа в конфигурации нет. Код выведет:

```text
Array
(
    [0] => Bitrix_Main_Numerator_Numerator
    [1] => Bitrix_Main_Numerator_Generator_RandomNumberGenerator
)
```

## Смотрите также

- [UserConfigurable::setConfig](set-config.md)
- [Numerator::getConfig](../../../numerator/get-config.md)
