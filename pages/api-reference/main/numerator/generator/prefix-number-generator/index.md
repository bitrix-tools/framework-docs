---
title: PrefixNumberGenerator — генератор префикса номера
description: Класс Bitrix\Main\Numerator\Generator\PrefixNumberGenerator подставляет вместо слова {PREFIX} строку из настроек нумератора.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Numerator\Generator`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `PrefixNumberGenerator` — генератор слова `{PREFIX}`. Генератор подставляет в номер строку из настройки `prefix`. Нумератор хранит префикс в своих настройках, поэтому префикс меняют, не трогая шаблон. Генератор доступен нумераторам любого типа.

Обычно с генератором работают через [Numerator](../../numerator/index.md). Префикс передают в конфигурации нумератора под ключом `PrefixNumberGenerator::getType()`.

## Методы класса

В таблице — методы, которых нет у базового класса [NumberGenerator](../number-generator/index.md). Класс реализует интерфейс настроек [UserConfigurable](../contract/user-configurable/index.md).

| Метод | Описание | С версии |
| --- | --- | --- |
| [setConfig](set-config.md) | Записывает префикс из конфигурации нумератора | |
| [getConfig](get-config.md) | Возвращает настройки генератора | |
| [getSettingsFields](get-settings-fields.md) | Возвращает описание поля префикса для формы | |
| [validateConfig](validate-config.md) | Проверяет конфигурацию нумератора | |

## Настройки генератора {#settings}

| Параметр | Тип | Описание |
| --- | --- | --- |
| `prefix` | `string` | Задает строку, которую генератор подставляет вместо `{PREFIX}`. По умолчанию — пустая строка |

## Константы

| Константа | Значение | Описание |
| --- | --- | --- |
| `TEMPLATE_WORD_PREFIX` | `PREFIX` | Служебное слово генератора без фигурных скобок |

## Наследование

Класс наследует [NumberGenerator](../number-generator/index.md).

### Реализация методов базового класса

| Метод | Особенность реализации |
| --- | --- |
| [parseTemplate](../number-generator/parse-template.md) | Подставляет значение `prefix` вместо `{PREFIX}` |
| [getTemplateWordsForParse](../number-generator/get-template-words-for-parse.md) | Возвращает `['{PREFIX}']` |
| [getTemplateWordsSettings](../number-generator/get-template-words-settings.md) | Возвращает подпись слова `{PREFIX}` из языкового файла |
| [getAvailableForType](../number-generator/get-available-for-type.md) | Возвращает `DEFAULT` — генератор доступен нумераторам любого типа |

### Унаследованные методы

Методы `parseTemplateForPreview` и `getType` работают как в классе [NumberGenerator](../number-generator/index.md).

## Примеры

**Пример.** Код создает нумератор с номерами вида `ACT-1`, `ACT-2` и выдает первый номер:

```php
<?php
use Bitrix\Main\Numerator\Generator\PrefixNumberGenerator;
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::create();
$numerator->setConfig([
    Numerator::getType() => [
        'name' => 'Нумератор актов',
        'template' => '{PREFIX}-{NUMBER}',
        'type' => 'VENDOR_MODULE_DOC',
    ],
    PrefixNumberGenerator::getType() => [
        'prefix' => 'ACT',
    ],
]);

$saveResult = $numerator->save();
if ($saveResult->isSuccess())
{
    echo Numerator::load($saveResult->getId())->getNext();
}
```

Код выведет `ACT-1`.

## Смотрите также

- [Numerator](../../numerator/index.md)
- [NumberGenerator](../number-generator/index.md)
- [Передать конфигурацию](../../../../../advanced/numerator.md#config)
