---
title: Проверить конфигурацию UserConfigurable::validateConfig
description: Метод интерфейса UserConfigurable::validateConfig проверяет конфигурацию нумератора до того, как генератор получит настройки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserConfigurable::validateConfig` проверяет конфигурацию нумератора и возвращает результат с ошибками. Нумератор вызывает метод в [Numerator::setConfig](../../../numerator/set-config.md) у каждого генератора с интерфейсом `UserConfigurable` и возвращает ошибки всех генераторов одним результатом.

Нумератор вызывает метод до [setConfig](set-config.md) генератора. Поэтому в `validateConfig` свойства генератора еще пустые. Берите настройки из параметра `$config`.

Сигнатура метода в интерфейсе `Bitrix\Main\Numerator\Generator\Contract\UserConfigurable`:

```php
public function validateConfig($config);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| config\* | `array` | Задает конфигурацию нумератора целиком. Настройки генератора находятся под ключом `getType()` генератора |

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Result`. Если хотя бы один генератор вернул ошибку, `Numerator::setConfig` возвращает результат с ошибками и не передает генераторам настройки.

Реализации [SequentNumberGenerator](../../sequent-number-generator/validate-config.md), [RandomNumberGenerator](../../random-number-generator/validate-config.md) и [PrefixNumberGenerator](../../prefix-number-generator/validate-config.md) не проверяют настройки и всегда возвращают результат без ошибок.

## Примеры

**Пример.** Генератор `QuarterNumberGenerator` из примера на странице [UserConfigurable](index.md) размещен в модуле `vendor.module` как класс `Vendor\Module\Numerator\QuarterNumberGenerator`. Генератор зарегистрирован по инструкции из раздела [Добавить генератор](../../../../../../advanced/numerator.md#add-generator). Код передает нумератору недопустимый формат квартала:

```php
<?php
use Bitrix\Main\Loader;
use Bitrix\Main\Numerator\Numerator;
use Vendor\Module\Numerator\QuarterNumberGenerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('vendor.module');

$numerator = Numerator::create();
$result = $numerator->setConfig([
    Numerator::getType() => [
        'name' => 'Квартальный нумератор',
        'template' => 'Q{QUARTER}-{NUMBER}',
        'type' => 'VENDOR_MODULE_DOC',
    ],
    QuarterNumberGenerator::getType() => [
        'format' => 'letter',
    ],
]);

echo implode(', ', $result->getErrorMessages());
```

Код выведет `Формат квартала должен быть arabic или roman`.

## Смотрите также

- [UserConfigurable::setConfig](set-config.md)
- [Numerator::setConfig](../../../numerator/set-config.md)
