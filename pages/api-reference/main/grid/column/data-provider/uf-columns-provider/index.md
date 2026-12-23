---
title: Grid\Column\DataProvider\UfColumnsProvider — колонки грида по пользовательским полям
description: Класс Bitrix\Main\Grid\Column\DataProvider\UfColumnsProvider создает колонки грида по пользовательским полям объекта, у которых включен показ в списке.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Column\DataProvider`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `UfColumnsProvider` — готовый [провайдер колонок](../index.md) для пользовательских полей. Он читает описания полей объекта через менеджер полей `$USER_FIELD_MANAGER` и создает колонку для каждого поля, у которого включен показ в списке.

Объект провайдера передайте в конструктор коллекции [Columns](../../columns/index.md) вместе с провайдером основных колонок, например [TabletColumnsProvider](../tablet-columns-provider/index.md).

Провайдер создает объекты колонок [Column](../../column/index.md) для серверного грида [Grid](../../../grid/index.md). Если код выводит грид без этого класса и описывает колонки массивами, возьмите [Grid\Uf\Base](../../../uf/base/index.md).

## Как создать провайдер {#create}

Конструктор принимает идентификатор объекта и настройки набора колонок:

```php
public function __construct(
    private string $entityId,
    private ?array $selectFields = null,
    private ?array $defaultFields = null,
    private bool $isDefaultShow = true,
)
```

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| entityId\* | `string` | Задает идентификатор объекта пользовательских полей, например `USER` |
| selectFields | `array`, `null` | Не ограничивает набор колонок. Провайдер передает массив в метод `GetUserFields` менеджера полей. Менеджер учитывает массив только при чтении значений конкретной записи. По умолчанию — `null` |
| defaultFields | `array`, `null` | Задает коды полей, колонки которых видны, пока пользователь не настроил грид. По умолчанию — `null` |
| isDefaultShow | `bool` | Задает, видны ли все колонки по умолчанию. Провайдер учитывает параметр, только если `defaultFields` пуст. По умолчанию — `true` |

Чтобы оставить в гриде только часть полей, отберите колонки в наследнике, как в [примере](#example).

Конструктор не принимает [настройки грида](../../../settings/index.md) и не вызывает конструктор родителя. Поэтому в наследнике `UfColumnsProvider` вызов `getSettings` завершается ошибкой `Error`. Если наследнику нужны настройки, передайте их в конструктор наследника и сохраните в его свойстве.

## Чем отличается эта реализация {#implementation}

Класс не объявляет новых открытых методов.

| Метод | Чем отличается эта реализация |
| --- | --- |
| [prepareColumns](../prepare-columns.md) | Читает описания полей на текущем языке `LANGUAGE_ID` и возвращает массив колонок `Column`. Ключи массива — коды полей |

## Какие поля не попадают в колонки {#skipped-fields}

Провайдер не создает колонку, если у поля выключен показ в списке — ключ `SHOW_IN_LIST` не равен `Y`. Кроме того, колонок нет у полей, которые не вернул менеджер полей. Например, менеджер не возвращает поле, если проверка прав его типа не разрешает доступ.

## Как поле превращается в колонку {#column}

Провайдер заполняет колонку из описания поля:

- идентификатор и список полей для запроса — код поля,
- название — подпись поля для списка на текущем языке из ключа `LIST_COLUMN_LABEL` или код поля, если подписи на этом языке нет,
- множественность — `true` для множественных полей,
- видимость по умолчанию — зависит от `defaultFields` и `isDefaultShow`,
- сортировка — не задана, поэтому сортировать по колонке нельзя,
- редактирование — выключено.

Если подпись поля — пустая строка, название колонки тоже пустое.

Тип колонки зависит от типа поля. Для множественного поля действуют эти же правила.

| Тип поля | Константа `Bitrix\Main\Grid\Column\Type` | Значение |
| --- | --- | --- |
| `double` | `Type::FLOAT` | `double` |
| `integer` | `Type::INT` | `int` |
| `boolean` | `Type::CHECKBOX` | `checkbox` |
| `date` и `datetime` | `Type::DATE` | `date` |
| Остальные типы, например `string`, `enumeration` и `file` | `Type::TEXT` | `text` |

Провайдер описывает только колонку, а не значение в ячейке. Для поля-списка или файла данные строки содержат идентификатор. Чтобы вывести значение, добавьте в сборщик строк [RowAssembler](../../../row/row-assembler/index.md) сборщик колонок `Bitrix\Main\Grid\Row\Assembler\Field\UfFieldAssembler`.

## Как изменить колонки {#extend}

Наследник может переопределить защищенные методы.

| Метод | Что делает | Если не переопределить |
| --- | --- | --- |
| `createColumnByField(array $field): Column` | Создает колонку по описанию поля | Задает название, тип и множественность. Чтобы включить сортировку, вызовите для результата родительского метода [setSort](../../column/set-sort.md) |
| `getColumnTypeByField(array $field): string` | Возвращает тип колонки | Выбирает тип по ключу `USER_TYPE_ID`. Если ключа нет, возвращает `Type::TEXT` |

Метод `prepareColumns` задает видимость по умолчанию после `createColumnByField`, поэтому вызов `setDefault` в `createColumnByField` не действует. Видимость задайте параметрами конструктора.

## Наследование {#inheritance}

Класс наследует [Grid\Column\DataProvider](../index.md). Провайдер не вызывает защищенные методы родителя `createColumn` и `createColumns`.

## Примеры {#example}

**Пример.** Наследник оставляет в гриде только поля из своего списка. Для примера код создает три поля тестового объекта `DEMO_GRID_UNIT`. У поля `UF_DEMO_NOTE` выключен показ в списке, а у поля `UF_DEMO_CHECKED` нет подписи. Код выводит колонки обычного провайдера и наследника, а в конце удаляет поля:

```php
<?php
use Bitrix\Main\Grid\Column\DataProvider\UfColumnsProvider;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitUfColumnsProvider extends UfColumnsProvider
{
    private const ALLOWED_FIELDS = ['UF_DEMO_WEIGHT'];

    public function prepareColumns(): array
    {
        return array_intersect_key(
            parent::prepareColumns(),
            array_flip(self::ALLOWED_FIELDS)
        );
    }
}

$userTypeEntity = new CUserTypeEntity();

try
{
    $userTypeEntity->Add([
        'ENTITY_ID' => 'DEMO_GRID_UNIT',
        'FIELD_NAME' => 'UF_DEMO_WEIGHT',
        'USER_TYPE_ID' => 'double',
        'SHOW_IN_LIST' => 'Y',
        'LIST_COLUMN_LABEL' => ['ru' => 'Вес', 'en' => 'Weight'],
    ]);
    $userTypeEntity->Add([
        'ENTITY_ID' => 'DEMO_GRID_UNIT',
        'FIELD_NAME' => 'UF_DEMO_CHECKED',
        'USER_TYPE_ID' => 'datetime',
        'MULTIPLE' => 'Y',
        'SHOW_IN_LIST' => 'Y',
    ]);
    $userTypeEntity->Add([
        'ENTITY_ID' => 'DEMO_GRID_UNIT',
        'FIELD_NAME' => 'UF_DEMO_NOTE',
        'USER_TYPE_ID' => 'string',
        'SHOW_IN_LIST' => 'N',
    ]);

    $provider = new UfColumnsProvider('DEMO_GRID_UNIT');
    foreach ($provider->prepareColumns() as $id => $column)
    {
        echo $id . ': ' . $column->getName()
            . ', ' . $column->getType()
            . ', ' . ($column->isMultiple() ? 'multiple' : 'single')
            . PHP_EOL
        ;
    }

    $limitedProvider = new DemoUnitUfColumnsProvider('DEMO_GRID_UNIT');
    echo implode(', ', array_keys($limitedProvider->prepareColumns()));
}
finally
{
    $userTypeEntity->DropEntity('DEMO_GRID_UNIT');
}
```

На сайте с русским языком код выведет:

```text
UF_DEMO_WEIGHT: Вес, double, single
UF_DEMO_CHECKED: UF_DEMO_CHECKED, date, multiple
UF_DEMO_WEIGHT
```

{% note warning "" %}

Передавайте в `DropEntity` только код тестового объекта. С кодом рабочего объекта, например `USER`, метод удалит все пользовательские поля этого объекта и таблицы с их значениями.

Пишите код объекта прописными латинскими буквами и не передавайте пустую строку. Метод убирает из кода объекта все символы, кроме `A-Z`, `0-9` и `_`. Если после этого код объекта пустой, метод удалит описания пользовательских полей всех объектов сайта.

{% endnote %}

## Смотрите также

- [Grid\Column\DataProvider\TabletColumnsProvider](../tablet-columns-provider/index.md)
- [Grid\Column\Columns](../../columns/index.md)
- [Grid\Uf\Base](../../../uf/base/index.md)
- [Пользовательские поля](../../../../../../cms-basics/userfields.md)
