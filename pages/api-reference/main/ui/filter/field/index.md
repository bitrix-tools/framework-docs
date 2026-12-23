---
title: Field — описания полей для main.ui.filter
description: 'Класс Bitrix\Main\UI\Filter\Field собирает готовые описания полей фильтра main.ui.filter — строки, числа, даты, списка, выбора объектов. По описанию JavaScript-код компонента выводит поле.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UI\Filter`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Field` собирает готовые описания полей фильтра `main.ui.filter`. Описание — это массив с типом, кодом, подписью, вариантами выбора и начальным значением. По этому массиву JavaScript-код компонента выводит поле. Все методы статические. Каждый метод готовит поле одного типа.

Для обычного фильтра класс не нужен. Опишите поля массивами с ключами `id`, `name` и `type` в параметре `FILTER` компонента. Компонент сам вызовет нужный метод через `Bitrix\Main\UI\Filter\FieldAdapter::adapt`. Подробнее — в разделе [Описать поля](../../../../../ui/main-ui-filter.md#opisat-polya) статьи о фильтре.

Вызывайте методы напрямую, если код сам отдает компоненту готовые описания. Например, так может работать контроллер, который загружает поля по запросу в режиме `LAZY_LOAD`. Если у контроллера есть исходные описания, прямые вызовы не нужны — преобразуйте описания методом `FieldAdapter::adapt`. Так делают защищенные методы `getList` и `getField` контроллера [Base](../../../controller/filter/base/index.md).

{% note warning "" %}

Не передавайте результат методов в параметр `FILTER`. В этом параметре компонент принимает исходное описание с ключами `id`, `name` и `type`, а методы возвращают готовое описание с ключами `ID`, `NAME` и `TYPE`.

{% endnote %}

Не путайте класс с [Bitrix\Main\Filter\Field](../../../filter/field/index.md). Тот класс — объект поля для серверного слоя `Bitrix\Main\Filter\Filter`. Его метод [toArray](../../../filter/field/to-array.md) возвращает исходное описание с ключами `id`, `name` и `type`.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [string](string.md) | Возвращает описание однострочного поля | |
| [textarea](textarea.md) | Возвращает описание многострочного поля | |
| [number](number.md) | Возвращает описание поля для точного числа или диапазона | |
| [date](date.md) | Возвращает описание поля для периода или точной даты | |
| [customDate](custom-date.md) | Возвращает описание поля для выбора дней, месяцев и лет | |
| [select](select.md) | Возвращает описание списка с выбором одного варианта | |
| [multiSelect](multi-select.md) | Возвращает описание списка с выбором нескольких вариантов | |
| [entitySelector](entity-selector.md) | Возвращает описание поля с диалогом `ui.entity-selector` | |
| [destSelector](dest-selector.md) | Возвращает описание поля с прежним селектором пользователей и отделов | |
| [customEntity](custom-entity.md) | Возвращает описание поля, в которое JavaScript-код страницы подставляет значение | |
| [custom](custom.md) | Возвращает описание поля с HTML-кодом приложения | |

## Какой метод вызывает компонент {#types}

Метод `FieldAdapter::adapt` выбирает метод класса `Field` по ключу `type` исходного описания. Класс `FieldAdapter` объявляет константы для ключа `type`, а класс `Bitrix\Main\UI\Filter\Type` — для ключа `TYPE`.

| `type` в параметре `FILTER` | Метод | `TYPE` в готовом описании |
| --- | --- | --- |
| `string`, не задан или неизвестен | [string](string.md) | `STRING` |
| `textarea` | [textarea](textarea.md) | `TEXTAREA` |
| `number` | [number](number.md) | `NUMBER` |
| `date` | [date](date.md) | `DATE` |
| `custom_date` | [customDate](custom-date.md) | `CUSTOM_DATE` |
| `list` | [select](select.md) | `SELECT` |
| `list` с параметром `multiple` | [multiSelect](multi-select.md) | `MULTI_SELECT` |
| `checkbox` | [select](select.md) с вариантами «Не указан», «Да» и «Нет» | `SELECT` |
| `entity_selector` | [entitySelector](entity-selector.md) | `ENTITY_SELECTOR` |
| `dest_selector` | [destSelector](dest-selector.md) | `DEST_SELECTOR` |
| `custom_entity` | [customEntity](custom-entity.md) | `CUSTOM_ENTITY` |
| `custom` | [custom](custom.md) | `CUSTOM` |

Метод `adapt` дополняет готовое описание ключами `SECTION_ID`, `ICON`, `HTML` и `ADDITIONAL_FILTER_ALLOWED`, если в исходном описании заданы `sectionId`, `icon`, `html` и `additionalFilter`. Методы класса `Field` не добавляют эти ключи. Исключение — метод [destSelector](dest-selector.md), который добавляет ключ `HTML`.

## Общие ключи описания {#fields}

Каждый метод возвращает эти ключи. Остальные ключи зависят от типа поля. Их описание — на страницах методов.

| Ключ | Тип | Описание |
| --- | --- | --- |
| `ID` | `string` | Идентификатор вида `field_<код поля>`. У методов [entitySelector](entity-selector.md) и [destSelector](dest-selector.md) может заканчиваться идентификатором фильтра |
| `TYPE` | `string` | Тип поля — значение константы класса `Bitrix\Main\UI\Filter\Type` |
| `NAME` | `string` | Код поля. По этому коду фильтр возвращает значение |
| `LABEL` | `string` | Подпись поля. Компонент показывает ее, если параметр `ENABLE_LABEL` равен `true` |

Описание хранит начальное значение в ключе `VALUE` или `VALUES`. Для полей пресета компонент подставляет вместо него значение из пресета.

Методы не проверяют, что код поля не пустой и не повторяется.

## Примеры

**Пример.** Контроллер `DemoUnitFilter` отдает компоненту поля по запросу. Он наследует [Base](../../../controller/filter/base/index.md) и вместо пустых массивов возвращает описания двух полей:

```php
<?php
use Bitrix\Main\Controller\Filter\Base;
use Bitrix\Main\Error;
use Bitrix\Main\UI\Filter\Field;
use Bitrix\Main\UI\Filter\NumberType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitFilter extends Base
{
    public function getListAction($filterId, $componentName, $signedParameters)
    {
        return array_values($this->getUnitFields());
    }

    public function getFieldAction($filterId, $id, $componentName, $signedParameters)
    {
        $field = $this->getUnitFields()[$id] ?? null;
        if ($field === null)
        {
            // Без ошибки JavaScript-код компонента примет null за описание поля
            $this->addError(new Error('Поле не найдено'));
        }

        return $field;
    }

    private function getUnitFields(): array
    {
        return [
            'NAME' => Field::string('NAME', '', 'Название'),
            'WEIGHT' => Field::number('WEIGHT', NumberType::RANGE, [], 'Вес'),
        ];
    }
}

$controller = new DemoUnitFilter();

foreach ($controller->getListAction('units_filter', '', '') as $field)
{
    echo $field['NAME'] . ': ' . $field['TYPE'] . ', ' . $field['LABEL'] . PHP_EOL;
}

echo $controller->getFieldAction('units_filter', 'WEIGHT', '', '')['SUB_TYPE']['VALUE'];
```

Код выведет:

```text
NAME: STRING, Название
WEIGHT: NUMBER, Вес
range
```

## Смотрите также

- [Фильтр main.ui.filter](../../../../../ui/main-ui-filter.md)
- [Options](../options/index.md)
- [Controller\Filter\Base](../../../controller/filter/base/index.md)
