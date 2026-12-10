---
title: NumberGenerator — базовый класс генератора номеров
description: Абстрактный класс Bitrix\Main\Numerator\Generator\NumberGenerator — базовый класс генераторов, которые подставляют значения вместо служебных слов в шаблоне нумератора.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Numerator\Generator`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `NumberGenerator` — базовый класс генераторов [нумератора](../../numerator/index.md). Генератор обрабатывает свои служебные слова в шаблоне, например `{NUMBER}` или `{YEAR}`, и подставляет вместо них значения. Унаследуйте от класса свой генератор, чтобы добавить новое служебное слово.

Встроенные генераторы `main` нумератор знает сам. Дополнительные генераторы нумератор получает из обработчиков события `onNumberGeneratorsClassesCollect` модуля `main`. Обработчик — статический метод `onGeneratorClassesCollect`, он уже реализован в базовом классе. Зарегистрируйте его для своего класса методом [EventManager::registerEventHandler](../../../event-manager/register-event-handler.md) при установке модуля.

Как создать генератор по шагам, смотрите в разделе [Добавить генератор](../../../../../advanced/numerator.md#add-generator) статьи «Нумератор».

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [parseTemplate](parse-template.md) | Подставляет значения вместо служебных слов генератора в шаблоне | |
| [parseTemplateForPreview](parse-template-for-preview.md) | Подставляет значения для предпросмотра и не меняет сохраненные данные | |
| [getTemplateWordsForParse](get-template-words-for-parse.md) | Возвращает служебные слова, которые обрабатывает генератор | |
| [getTemplateWordsSettings](get-template-words-settings.md) | Возвращает подписи служебных слов для интерфейса | |
| [getAvailableForType](get-available-for-type.md) | Возвращает тип нумератора, которому доступен генератор | |
| [getType](get-type.md) | Возвращает ключ настроек генератора в конфигурации нумератора | |

## Что нужно реализовать в наследнике

- Метод [parseTemplate](parse-template.md) объявлен абстрактным.
- Статические методы [getTemplateWordsForParse](get-template-words-for-parse.md), [getTemplateWordsSettings](get-template-words-settings.md) и [getAvailableForType](get-available-for-type.md) в базовом классе выбрасывают `Bitrix\Main\NotImplementedException`.
- Если у генератора есть настройки, реализуйте интерфейс [UserConfigurable](../contract/user-configurable/index.md) с методами `setConfig`, `getConfig`, `getSettingsFields` и `validateConfig`. Пример реализации — [SequentNumberGenerator](../sequent-number-generator/index.md). Если генератору нужны данные объекта, реализуйте интерфейс [DynamicConfigurable](../contract/dynamic-configurable/index.md).

Для наследников в классе есть защищенные методы:

- `getPatternFor($word)` — возвращает служебное слово в фигурных скобках, например `{WEEK}` для `WEEK`,
- `setFromArrayOrDefault($value, $config, $default = null, $type = null)` — записывает в свойство `$value` значение одноименного ключа из `$config` или значение по умолчанию. Параметр `$type` приводит значение к типу `'int'`, `'string'` или `'bool'`.

## Константы

| Константа | Значение | Описание |
| --- | --- | --- |
| `SYMBOL_START` | `{` | Начало служебного слова |
| `SYMBOL_END` | `}` | Конец служебного слова |
| `USER_DEFINED_SYMBOL_START` | `{USER_DEFINED:` | Начало слова, которое добавил обработчик события `onBuildNumeratorTemplateWordsList` |
| `USER_DEFINED_SYMBOL_END` | `}` | Конец слова, которое добавил обработчик события `onBuildNumeratorTemplateWordsList` |

## Реализации

| Класс | Служебные слова | Собственные методы |
| --- | --- | --- |
| [SequentNumberGenerator](../sequent-number-generator/index.md) | `{NUMBER}` | Методы интерфейсов [UserConfigurable](../contract/user-configurable/index.md) и [Sequenceable](../contract/sequenceable/index.md) — [setConfig](../sequent-number-generator/set-config.md), [getConfig](../sequent-number-generator/get-config.md), [getSettingsFields](../sequent-number-generator/get-settings-fields.md), [validateConfig](../sequent-number-generator/validate-config.md), [getNextNumber](../sequent-number-generator/get-next-number.md), [setNextNumber](../sequent-number-generator/set-next-number.md), [setNumberHash](../sequent-number-generator/set-number-hash.md) |
| [DateNumberGenerator](../date-number-generator/index.md) | `{DAY}`, `{MONTH}`, `{YEAR}` | Нет |
| [RandomNumberGenerator](../random-number-generator/index.md) | `{RANDOM}` | Методы интерфейса [UserConfigurable](../contract/user-configurable/index.md) — [setConfig](../random-number-generator/set-config.md), [getConfig](../random-number-generator/get-config.md), [getSettingsFields](../random-number-generator/get-settings-fields.md), [validateConfig](../random-number-generator/validate-config.md) |
| [PrefixNumberGenerator](../prefix-number-generator/index.md) | `{PREFIX}` | Методы интерфейса [UserConfigurable](../contract/user-configurable/index.md) — [setConfig](../prefix-number-generator/set-config.md), [getConfig](../prefix-number-generator/get-config.md), [getSettingsFields](../prefix-number-generator/get-settings-fields.md), [validateConfig](../prefix-number-generator/validate-config.md) |

Все четыре класса находятся в пространстве имен `Bitrix\Main\Numerator\Generator` и доступны нумераторам любого типа.

## Примеры

**Пример.** Генератор `WeekNumberGenerator` подставляет вместо слова `{WEEK}` номер недели года:

```php
<?php
use Bitrix\Main\Numerator\Generator\NumberGenerator;
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class WeekNumberGenerator extends NumberGenerator
{
    const TEMPLATE_WORD_WEEK = 'WEEK';

    public function parseTemplate($template)
    {
        return str_replace(static::getPatternFor(static::TEMPLATE_WORD_WEEK), date('W'), $template);
    }

    public static function getTemplateWordsForParse()
    {
        return [static::getPatternFor(static::TEMPLATE_WORD_WEEK)];
    }

    public static function getTemplateWordsSettings()
    {
        return [static::getPatternFor(static::TEMPLATE_WORD_WEEK) => 'Неделя года'];
    }

    public static function getAvailableForType()
    {
        return Numerator::NUMERATOR_DEFAULT_TYPE;
    }
}

echo (new WeekNumberGenerator())->parseTemplate('W{WEEK}-{NUMBER}');
```

Код выведет шаблон с номером текущей недели, например `W07-{NUMBER}`. Слово `{NUMBER}` генератор оставляет без изменений, его обработает другой генератор.

## Смотрите также

- [SequentNumberGenerator](../sequent-number-generator/index.md)
- [Numerator](../../numerator/index.md)
- [Добавить генератор](../../../../../advanced/numerator.md#add-generator)
