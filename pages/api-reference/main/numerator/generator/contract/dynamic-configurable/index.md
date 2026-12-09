---
title: DynamicConfigurable — интерфейс генератора с контекстом
description: Интерфейс Bitrix\Main\Numerator\Generator\Contract\DynamicConfigurable реализует генератор номера, которому нужны данные объекта, для которого выдают номер.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Numerator\Generator\Contract`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `DynamicConfigurable` реализует генератор, которому для номера нужны данные объекта, например идентификатор заказа. Такие данные называют контекстом. Нумератор передает контекст генератору перед выдачей номера.

Контекст передают в [Numerator::setDynamicConfig](../../../numerator/set-dynamic-config.md) или вторым параметром [Numerator::load](../../../numerator/load.md). Класс генератора наследует [NumberGenerator](../../number-generator/index.md) и реализует интерфейс.

## Методы интерфейса

| Метод | Описание | С версии |
| --- | --- | --- |
| [setDynamicConfig](set-dynamic-config.md) | Принимает контекст от нумератора | |

## Служебные слова с контекстом {#context-words}

Генераторы модулей `sale`, `crm` и `documentgenerator` добавляют служебные слова, которые заполняются из контекста. Если шаблон нумератора содержит такое слово, передайте контекст из таблицы.

| Модуль | Служебное слово | Контекст |
| --- | --- | --- |
| `sale` | `{ORDER_ID}` | Массив с ключом `ORDER_ID` |
| `sale` | `{USER_ID_ORDERS_COUNT}` | Массив с ключом `ORDER_ID` |
| `crm` | `{INVOICE_ID}` | Массив с ключом `ORDER_ID` |
| `crm` | `{USER_ID_INVOICES_COUNT}` | Массив с ключом `ORDER_ID` |
| `crm` | `{QUOTE_ID}` | Массив с ключом `QUOTE_ID` |
| `crm` | `{USER_ID_QUOTES_COUNT}` | Массив с ключом `QUOTE_ID` |
| `documentgenerator` | `{SELF_ID}`, `{SELF_COMPANY_ID}`, `{CLIENT_ID}` | Объект `Bitrix\DocumentGenerator\Integration\Numerator\DocumentNumerable` |

## Примеры

**Пример.** Генератор `DocTypeNumberGenerator` подставляет вместо слова `{DOC_TYPE}` тип документа из контекста:

```php
<?php
use Bitrix\Main\Numerator\Generator\Contract\DynamicConfigurable;
use Bitrix\Main\Numerator\Generator\NumberGenerator;
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DocTypeNumberGenerator extends NumberGenerator implements DynamicConfigurable
{
    const TEMPLATE_WORD_DOC_TYPE = 'DOC_TYPE';

    protected $docType;

    public function setDynamicConfig($config)
    {
        if (is_array($config) && isset($config['DOC_TYPE']))
        {
            $this->docType = (string)$config['DOC_TYPE'];
        }
    }

    public function parseTemplate($template)
    {
        if ($this->docType === null)
        {
            return $template;
        }

        return str_replace(static::getPatternFor(static::TEMPLATE_WORD_DOC_TYPE), $this->docType, $template);
    }

    public static function getTemplateWordsForParse()
    {
        return [static::getPatternFor(static::TEMPLATE_WORD_DOC_TYPE)];
    }

    public static function getTemplateWordsSettings()
    {
        return [static::getPatternFor(static::TEMPLATE_WORD_DOC_TYPE) => 'Тип документа'];
    }

    public static function getAvailableForType()
    {
        return Numerator::NUMERATOR_DEFAULT_TYPE;
    }
}

$generator = new DocTypeNumberGenerator();
$generator->setDynamicConfig(['DOC_TYPE' => 'ACT']);

echo $generator->parseTemplate('{DOC_TYPE}-{NUMBER}');
```

Код выведет `ACT-{NUMBER}`. Чтобы нумератор использовал генератор, зарегистрируйте его по инструкции из раздела [Добавить генератор](../../../../../../advanced/numerator.md#add-generator).

## Смотрите также

- [Numerator::setDynamicConfig](../../../numerator/set-dynamic-config.md)
- [NumberGenerator](../../number-generator/index.md)
- [Передать контекст](../../../../../../advanced/numerator.md#context)
