---
title: RandomNumberGenerator — генератор случайной части номера
description: Класс Bitrix\Main\Numerator\Generator\RandomNumberGenerator подставляет вместо слова {RANDOM} случайную строку из заглавных латинских букв и цифр.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Numerator\Generator`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `RandomNumberGenerator` — генератор слова `{RANDOM}`. Генератор подставляет в номер случайную строку из заглавных латинских букв и цифр. Настройка `length` задает длину строки. Генератор доступен нумераторам любого типа.

Обычно с генератором работают через [Numerator](../../numerator/index.md). Длину строки передают в конфигурации нумератора под ключом `RandomNumberGenerator::getType()`.

## Методы класса

В таблице — методы, которых нет у базового класса [NumberGenerator](../number-generator/index.md). Класс реализует интерфейс настроек [UserConfigurable](../contract/user-configurable/index.md).

| Метод | Описание | С версии |
| --- | --- | --- |
| [setConfig](set-config.md) | Записывает длину строки из конфигурации нумератора | |
| [getConfig](get-config.md) | Возвращает настройки генератора | |
| [getSettingsFields](get-settings-fields.md) | Возвращает описание поля длины для формы | |
| [validateConfig](validate-config.md) | Проверяет конфигурацию нумератора | |

## Настройки генератора {#settings}

| Параметр | Тип | Описание |
| --- | --- | --- |
| `length` | `int` | Задает длину случайной строки. Если значение меньше `1`, генератор подставляет пустую строку. По умолчанию — `5` |

## Константы

| Константа | Значение | Описание |
| --- | --- | --- |
| `TEMPLATE_WORD_RANDOM` | `RANDOM` | Служебное слово генератора без фигурных скобок |

## Наследование

Класс наследует [NumberGenerator](../number-generator/index.md).

### Реализация методов базового класса

| Метод | Особенность реализации |
| --- | --- |
| [parseTemplate](../number-generator/parse-template.md) | Создает случайную строку длиной `length` и подставляет ее вместо всех `{RANDOM}` в шаблоне. В каждой паре символов строки одна буква и одна цифра |
| [getTemplateWordsForParse](../number-generator/get-template-words-for-parse.md) | Возвращает `['{RANDOM}']` |
| [getTemplateWordsSettings](../number-generator/get-template-words-settings.md) | Возвращает подпись слова `{RANDOM}` из языкового файла |
| [getAvailableForType](../number-generator/get-available-for-type.md) | Возвращает `DEFAULT` — генератор доступен нумераторам любого типа |

### Унаследованные методы

Методы `parseTemplateForPreview` и `getType` работают как в классе [NumberGenerator](../number-generator/index.md). Предпросмотр создает новую случайную строку, поэтому номер из [Numerator::previewNextNumber](../../numerator/preview-next-number.md) может не совпасть с номером из [Numerator::getNext](../../numerator/get-next.md).

## Примеры

**Пример.** Код создает нумератор с номерами из префикса и восьми случайных символов и выдает первый номер:

```php
<?php
use Bitrix\Main\Numerator\Generator\PrefixNumberGenerator;
use Bitrix\Main\Numerator\Generator\RandomNumberGenerator;
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::create();
$numerator->setConfig([
    Numerator::getType() => [
        'name' => 'Нумератор пропусков',
        'template' => '{PREFIX}-{RANDOM}',
        'type' => 'VENDOR_MODULE_DOC',
    ],
    PrefixNumberGenerator::getType() => [
        'prefix' => 'PASS',
    ],
    RandomNumberGenerator::getType() => [
        'length' => 8,
    ],
]);

$saveResult = $numerator->save();
if ($saveResult->isSuccess())
{
    echo Numerator::load($saveResult->getId())->getNext();
}
```

Код выведет номер вида `PASS-P3T27W3E`.

## Смотрите также

- [Numerator](../../numerator/index.md)
- [NumberGenerator](../number-generator/index.md)
- [Передать конфигурацию](../../../../../advanced/numerator.md#config)
