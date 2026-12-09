---
title: Numerator — нумератор номеров по шаблону
description: Класс Bitrix\Main\Numerator\Numerator создает, загружает, изменяет и удаляет нумераторы и выдает номера документов по шаблону со служебными словами.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Numerator`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Numerator` выдает номера по шаблону, например номера документов, счетов или заказов. В шаблоне стоят служебные слова `{NUMBER}`, `{YEAR}`, `{RANDOM}` и другие, вместо них генераторы подставляют значения. Настройки и счетчики нумератор хранит в базе данных, поэтому номера продолжаются между запросами.

Нумератор создают и сохраняют один раз методами [create](create.md), [setConfig](set-config.md) и [save](save.md). При выдаче номера нумератор загружают методом [load](load.md) или [loadByCode](load-by-code.md) и получают номер методом [getNext](get-next.md). Конструктор класса закрыт, объект создает только метод `create`.

Сценарии работы с нумератором, состав конфигурации и создание своего генератора описаны в статье [Нумератор](../../../../advanced/numerator.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [create](create.md) | Создает пустой объект нумератора | |
| [setConfig](set-config.md) | Проверяет конфигурацию и передает ее нумератору и генераторам | |
| [save](save.md) | Сохраняет нумератор в базу данных | |
| [load](load.md) | Загружает нумератор по идентификатору | |
| [loadByCode](load-by-code.md) | Загружает нумератор по символьному коду | |
| [getNext](get-next.md) | Возвращает следующий номер и увеличивает счетчик | |
| [previewNextNumber](preview-next-number.md) | Возвращает следующий номер, не меняя счетчик | |
| [hasSequentialNumber](has-sequential-number.md) | Проверяет, есть ли в шаблоне слово `{NUMBER}` | |
| [previewNextSequentialNumber](preview-next-sequential-number.md) | Возвращает число, которое заменит `{NUMBER}` в следующем номере | |
| [setNextSequentialNumber](set-next-sequential-number.md) | Задает следующее значение счетчика | |
| [setHash](set-hash.md) | Выбирает счетчик по хешу объекта `Hashable` | |
| [setDynamicConfig](set-dynamic-config.md) | Передает генераторам данные объекта, для которого выдают номер | |
| [getConfig](get-config.md) | Возвращает текущую конфигурацию нумератора | |
| [getId](get-id.md) | Возвращает идентификатор нумератора | |
| [update](update.md) | Заменяет сохраненную конфигурацию нумератора | |
| [delete](delete.md) | Удаляет нумератор и его счетчики | |
| [getListByType](get-list-by-type.md) | Возвращает поля всех нумераторов типа | |
| [getOneByType](get-one-by-type.md) | Возвращает поля одного нумератора типа | |
| [getTemplateWordsForType](get-template-words-for-type.md) | Возвращает служебные слова генераторов, доступных типу | |
| [getSettingsFields](get-settings-fields.md) | Возвращает описание полей настроек для формы | |
| [getType](get-type.md) | Возвращает ключ настроек нумератора в конфигурации | |

## Константы

| Константа | Значение | Описание |
| --- | --- | --- |
| `NUMERATOR_DEFAULT_TYPE` | `DEFAULT` | Тип нумератора, если тип не задан. Генератор с этим значением `getAvailableForType` доступен нумераторам любого типа |
| `NUMERATOR_ALL_GENERATORS_TYPE` | `ALL` | Значение для методов `getListByType` и `getTemplateWordsForType`, которое выбирает нумераторы или генераторы всех типов. Нумератор с этим типом получает генераторы всех типов |

## Примеры

**Пример.** Код создает нумератор типа `VENDOR_MODULE_DOC` с кодом `vendor_module_doc`. Нумератор выдает номера вида `DOC-00001`. Этот нумератор используют примеры на страницах методов класса:

```php
<?php
use Bitrix\Main\Numerator\Generator\SequentNumberGenerator;
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::create();
$configResult = $numerator->setConfig([
    Numerator::getType() => [
        'name' => 'Нумератор документов',
        'template' => 'DOC-{NUMBER}',
        'type' => 'VENDOR_MODULE_DOC',
        'code' => 'vendor_module_doc',
    ],
    SequentNumberGenerator::getType() => [
        'length' => 5,
    ],
]);

if ($configResult->isSuccess())
{
    $saveResult = $numerator->save();
    echo $saveResult->isSuccess() ? $saveResult->getId() : implode(', ', $saveResult->getErrorMessages());
}
else
{
    echo implode(', ', $configResult->getErrorMessages());
}
```

Код выведет идентификатор нового нумератора.

## Смотрите также

- [NumberGenerator](../generator/number-generator/index.md)
- [SequentNumberGenerator](../generator/sequent-number-generator/index.md)
- [Hashable](../hashable/index.md)
- [NumeratorTable](../model/numerator-table/index.md)
- [Нумератор](../../../../advanced/numerator.md)
