---
title: UserConfigurable — интерфейс генератора с настройками
description: Интерфейс Bitrix\Main\Numerator\Generator\Contract\UserConfigurable реализует генератор номера с настройками, которые нумератор хранит в базе данных.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Numerator\Generator\Contract`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `UserConfigurable` реализует генератор, у которого есть настройки, например длина случайной строки или начало счетчика. Нумератор передает генератору настройки из своей конфигурации, сохраняет их в базу данных и возвращает описание полей настроек для формы.

В ядре интерфейс реализуют генераторы [SequentNumberGenerator](../../sequent-number-generator/index.md), [RandomNumberGenerator](../../random-number-generator/index.md) и [PrefixNumberGenerator](../../prefix-number-generator/index.md). У генератора [DateNumberGenerator](../../date-number-generator/index.md) настроек нет, и он не реализует интерфейс.

Генератор разработчика с настройками наследует [NumberGenerator](../../number-generator/index.md) и реализует интерфейс.

## Методы интерфейса

| Метод | Описание | С версии |
| --- | --- | --- |
| [setConfig](set-config.md) | Принимает настройки генератора | |
| [getConfig](get-config.md) | Возвращает настройки генератора для сохранения | |
| [getSettingsFields](get-settings-fields.md) | Возвращает описание полей настроек для формы | |
| [validateConfig](validate-config.md) | Проверяет конфигурацию нумератора | |

## Как нумератор вызывает методы {#numerator-calls}

Нумератор проверяет интерфейс у каждого генератора нумератора и вызывает методы в таких случаях:

- [Numerator::setConfig](../../../numerator/set-config.md) вызывает `validateConfig` у каждого генератора и передает конфигурацию нумератора целиком, а если ошибок нет — вызывает `setConfig` с массивом под ключом `getType()` генератора,
- [Numerator::getConfig](../../../numerator/get-config.md) и [Numerator::save](../../../numerator/save.md) вызывают `getConfig` и записывают результат под ключом `getType()` генератора,
- [Numerator::getSettingsFields](../../../numerator/get-settings-fields.md) вызывает статический `getSettingsFields` у классов генераторов с интерфейсом, доступных типу нумератора.

Методы `Numerator::load` и `Numerator::update` передают конфигурацию генераторам так же, как `Numerator::setConfig`.

## Примеры

**Пример.** Генератор `QuarterNumberGenerator` подставляет вместо слова `{QUARTER}` номер квартала. Настройка `format` задает вид номера квартала — арабские или римские цифры:

```php
<?php
use Bitrix\Main\Error;
use Bitrix\Main\Numerator\Generator\Contract\UserConfigurable;
use Bitrix\Main\Numerator\Generator\NumberGenerator;
use Bitrix\Main\Numerator\Numerator;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class QuarterNumberGenerator extends NumberGenerator implements UserConfigurable
{
    const TEMPLATE_WORD_QUARTER = 'QUARTER';
    const FORMATS = ['arabic', 'roman'];

    protected $format;

    public function setConfig($config)
    {
        $this->setFromArrayOrDefault('format', $config, 'arabic', 'string');
    }

    public function getConfig()
    {
        return ['format' => $this->format];
    }

    public function validateConfig($config)
    {
        $result = new Result();
        $format = $config[static::getType()]['format'] ?? 'arabic';
        if (!in_array($format, static::FORMATS, true))
        {
            $result->addError(new Error('Формат квартала должен быть arabic или roman'));
        }

        return $result;
    }

    public static function getSettingsFields()
    {
        return [
            [
                'settingName' => 'format',
                'type' => 'string',
                'default' => 'arabic',
                'title' => 'Формат квартала',
            ],
        ];
    }

    public function parseTemplate($template)
    {
        $quarter = (int)ceil(date('n') / 3);
        $value = $this->format === 'roman' ? ['I', 'II', 'III', 'IV'][$quarter - 1] : (string)$quarter;

        return str_replace(static::getPatternFor(static::TEMPLATE_WORD_QUARTER), $value, $template);
    }

    public static function getTemplateWordsForParse()
    {
        return [static::getPatternFor(static::TEMPLATE_WORD_QUARTER)];
    }

    public static function getTemplateWordsSettings()
    {
        return [static::getPatternFor(static::TEMPLATE_WORD_QUARTER) => 'Квартал'];
    }

    public static function getAvailableForType()
    {
        return Numerator::NUMERATOR_DEFAULT_TYPE;
    }
}

$config = [QuarterNumberGenerator::getType() => ['format' => 'roman']];

$generator = new QuarterNumberGenerator();
$result = $generator->validateConfig($config);
if ($result->isSuccess())
{
    $generator->setConfig($config[QuarterNumberGenerator::getType()]);
    echo $generator->parseTemplate('Q{QUARTER}-{NUMBER}');
}
```

Код вызывает методы в том же порядке, что и нумератор. В четвертом квартале код выведет `QIV-{NUMBER}`. Чтобы нумератор использовал генератор, зарегистрируйте его по инструкции из раздела [Добавить генератор](../../../../../../advanced/numerator.md#add-generator).

## Смотрите также

- [NumberGenerator](../../number-generator/index.md)
- [Numerator::setConfig](../../../numerator/set-config.md)
- [Создать класс генератора](../../../../../../advanced/numerator.md#generator-class)
