---
title: SequentNumberGenerator — генератор последовательного номера
description: Класс Bitrix\Main\Numerator\Generator\SequentNumberGenerator подставляет вместо слова {NUMBER} число из счетчика нумератора и хранит настройки счетчика.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Numerator\Generator`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `SequentNumberGenerator` — генератор слова `{NUMBER}`. Генератор подставляет в номер число из счетчика нумератора и увеличивает счетчик на шаг. Генератор доступен нумераторам любого типа.

Обычно с генератором работают через [Numerator](../../numerator/index.md). Настройки генератора передают в конфигурации нумератора под ключом `SequentNumberGenerator::getType()`, счетчик меняют методами нумератора [previewNextSequentialNumber](../../numerator/preview-next-sequential-number.md) и [setNextSequentialNumber](../../numerator/set-next-sequential-number.md).

## Методы класса

В таблице — методы, которых нет у базового класса [NumberGenerator](../number-generator/index.md). Класс реализует интерфейс настроек `Bitrix\Main\Numerator\Generator\Contract\UserConfigurable` и интерфейс счетчика `Bitrix\Main\Numerator\Generator\Contract\Sequenceable`.

| Метод | Описание | С версии |
| --- | --- | --- |
| [setConfig](set-config.md) | Записывает настройки генератора из конфигурации нумератора | |
| [getConfig](get-config.md) | Возвращает настройки генератора | |
| [getSettingsFields](get-settings-fields.md) | Возвращает описание полей настроек для формы | |
| [validateConfig](validate-config.md) | Проверяет конфигурацию нумератора | |
| [getNextNumber](get-next-number.md) | Возвращает следующее значение счетчика, не меняя его | |
| [setNextNumber](set-next-number.md) | Задает следующее значение счетчика | |
| [setNumberHash](set-number-hash.md) | Выбирает счетчик по хешу | |

## Настройки генератора {#settings}

| Параметр | Тип | Описание |
| --- | --- | --- |
| `start` | `int` | Задает число, с которого начинается счетчик. По умолчанию — `1` |
| `step` | `int` | Задает шаг увеличения счетчика. По умолчанию — `1` |
| `length` | `int` | Задает минимальную длину номера. Генератор дополняет короткий номер слева строкой из `padString`. По умолчанию — `0` |
| `padString` | `string` | Задает строку для дополнения номера до длины `length`. По умолчанию — `'0'` |
| `periodicBy` | `string` | Задает период сброса счетчика в `start` — `day`, `month` или `year`. По умолчанию счетчик не сбрасывается |
| `timezone` | `string` | Задает идентификатор часового пояса PHP, по которому генератор определяет новый период. Если пояс не задан, генератор считает период по UTC |
| `isDirectNumeration` | `bool` | Включает сквозную нумерацию — один счетчик без учета хеша. По умолчанию — `false` |

## Константы

| Константа | Значение | Описание |
| --- | --- | --- |
| `DAY` | `day` | Значение `periodicBy` для сброса счетчика каждый день |
| `MONTH` | `month` | Значение `periodicBy` для сброса счетчика каждый месяц |
| `YEAR` | `year` | Значение `periodicBy` для сброса счетчика каждый год |
| `TEMPLATE_WORD_NUMBER` | `NUMBER` | Служебное слово генератора без фигурных скобок |

## Наследование

Класс наследует [NumberGenerator](../number-generator/index.md).

### Реализация методов базового класса

| Метод | Особенность реализации |
| --- | --- |
| [parseTemplate](../number-generator/parse-template.md) | Берет число из счетчика, увеличивает счетчик в базе данных на `step` и подставляет число вместо `{NUMBER}`. Если задан `length`, дополняет число слева строкой `padString`. |
| [parseTemplateForPreview](../number-generator/parse-template-for-preview.md) | Подставляет следующее число из счетчика, но не увеличивает и не создает счетчик |
| [getTemplateWordsForParse](../number-generator/get-template-words-for-parse.md) | Возвращает `['{NUMBER}']` |
| [getTemplateWordsSettings](../number-generator/get-template-words-settings.md) | Возвращает подпись слова `{NUMBER}` из языкового файла |
| [getAvailableForType](../number-generator/get-available-for-type.md) | Возвращает `DEFAULT` — генератор доступен нумераторам любого типа |

### Унаследованные методы

Метод `getType` работает как в классе [NumberGenerator](../number-generator/index.md).

## Примеры

**Пример.** Код создает нумератор с номерами вида `00100`, `00110`, `00120` и выдает первый номер:

```php
<?php
use Bitrix\Main\Numerator\Generator\SequentNumberGenerator;
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::create();
$numerator->setConfig([
    Numerator::getType() => [
        'name' => 'Нумератор накладных',
        'template' => '{NUMBER}',
        'type' => 'VENDOR_MODULE_DOC',
    ],
    SequentNumberGenerator::getType() => [
        'start' => 100,
        'step' => 10,
        'length' => 5,
    ],
]);

$saveResult = $numerator->save();
if ($saveResult->isSuccess())
{
    echo Numerator::load($saveResult->getId())->getNext();
}
```

Код выведет `00100`.

## Смотрите также

- [Numerator](../../numerator/index.md)
- [NumberGenerator](../number-generator/index.md)
- [Передать конфигурацию](../../../../../advanced/numerator.md#config)
