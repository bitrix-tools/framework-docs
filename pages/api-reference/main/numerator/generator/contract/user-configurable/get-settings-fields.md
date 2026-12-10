---
title: Получить поля формы настроек UserConfigurable::getSettingsFields
description: Статический метод интерфейса UserConfigurable::getSettingsFields возвращает описание полей настроек генератора для формы в интерфейсе.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserConfigurable::getSettingsFields` возвращает описание полей настроек генератора для формы в интерфейсе. Нумератор вызывает метод в [Numerator::getSettingsFields](../../../numerator/get-settings-fields.md) и добавляет результат в элемент `settingsFields` под ключом `getType()` генератора.

Метод статический. Нумератор вызывает его у класса генератора, а не у объекта.

Сигнатура метода в интерфейсе `Bitrix\Main\Numerator\Generator\Contract\UserConfigurable`:

```php
public static function getSettingsFields();
```

## Возвращаемое значение

Метод возвращает список полей. Реализации в ядре описывают каждое поле массивом с ключами:

#|
|| Ключ | Описание ||
|| settingName<br>`string` | Имя настройки, которое генератор принимает в `setConfig` ||
|| type<br>`string` | Тип поля формы — `int`, `string`, `array` или `boolean` ||
|| title<br>`string` | Подпись поля ||
|| default<br>`mixed` | Значение по умолчанию. Ключа нет, если значения по умолчанию нет ||
|| values<br>`array` | Варианты значения. Есть у полей `periodicBy` и `timezone` генератора `SequentNumberGenerator` ||
|#

| Реализация | Поля |
| --- | --- |
| [SequentNumberGenerator::getSettingsFields](../../sequent-number-generator/get-settings-fields.md) | `length`, `padString`, `start`, `step`, `periodicBy`, `timezone`, `isDirectNumeration` |
| [RandomNumberGenerator::getSettingsFields](../../random-number-generator/get-settings-fields.md) | `length` |
| [PrefixNumberGenerator::getSettingsFields](../../prefix-number-generator/get-settings-fields.md) | `prefix` |

## Примеры

**Пример.** Код выводит, для каких генераторов нумератор типа `VENDOR_MODULE_DOC` возвращает поля настроек:

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$settings = Numerator::getSettingsFields('VENDOR_MODULE_DOC');
print_r(array_keys($settings['settingsFields']));
```

Поля нумератора идут первыми. Генератор `DateNumberGenerator` не реализует интерфейс, и его полей нет. Код выведет:

```text
Array
(
    [0] => Bitrix_Main_Numerator_Numerator
    [1] => Bitrix_Main_Numerator_Generator_SequentNumberGenerator
    [2] => Bitrix_Main_Numerator_Generator_RandomNumberGenerator
    [3] => Bitrix_Main_Numerator_Generator_PrefixNumberGenerator
)
```

## Смотрите также

- [Numerator::getSettingsFields](../../../numerator/get-settings-fields.md)
- [UserConfigurable::setConfig](set-config.md)
