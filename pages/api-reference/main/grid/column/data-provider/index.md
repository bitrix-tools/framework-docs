---
title: Grid\Column\DataProvider — провайдер колонок грида
description: Абстрактный класс Bitrix\Main\Grid\Column\DataProvider — основа для провайдера, который описывает колонки своего грида.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Column`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Абстрактный класс `DataProvider` описывает колонки грида. Чтобы задать колонки своего грида, создайте наследника и реализуйте метод [prepareColumns](prepare-columns.md). Объект наследника передайте в конструктор коллекции [Columns](../columns/index.md).

Колонки можно разделить между несколькими провайдерами, например по таблицам, из которых грид берет данные.

Ядро содержит готовые провайдеры в пространстве имен `Bitrix\Main\Grid\Column\DataProvider`. Класс [TabletColumnsProvider](tablet-columns-provider/index.md) создает колонки по скалярным полям ORM-класса, класс [UfColumnsProvider](uf-columns-provider/index.md) — по пользовательским полям.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [prepareColumns](prepare-columns.md) | Возвращает колонки провайдера | |

## Как описать колонки

Конструктор `__construct(?Settings $settings = null)` принимает настройки грида — объект [Settings](../../settings/index.md). Если провайдеру настройки не нужны, создайте его без аргументов.

Внутри наследника доступны защищенные методы.

| Метод | Описание |
| --- | --- |
| `createColumns(array $columns): array` | Создает колонки из массива описаний. Ключи — идентификаторы колонок, значения — массивы параметров. Возвращает массив с идентификаторами в ключах |
| `createColumn(string $columnId, array $params = []): Column` | Создает одну колонку. Переопределите метод, чтобы изменить создание всех колонок провайдера |
| `getSettings(): Settings` | Возвращает настройки, которые передали в конструктор. Если их не передали, PHP выбрасывает `TypeError`. Наследник не может переопределить метод |

Основные параметры колонки:

| Параметр | Тип | Описание |
| --- | --- | --- |
| `name` | `string` | Задает название колонки |
| `type` | `string` | Задает тип — константу класса `Bitrix\Main\Grid\Column\Type`. По умолчанию — `Type::TEXT` |
| `default` | `bool` | Показывает колонку, пока пользователь не настроил грид. По умолчанию — `false` |
| `sort` | `string` | Задает поле для сортировки. Без параметра колонку нельзя сортировать |
| `select` | `array` | Задает список полей для запроса данных. По умолчанию — идентификатор колонки |
| `necessary` | `bool` | Добавляет поля колонки в запрос, даже если колонка скрыта. По умолчанию — `false` |
| `editable` | `bool`, [Bitrix\Main\Grid\Column\Editable\Config](../editable/config/index.md) | Разрешает редактировать значения в гриде. Значение `true` создает настройку по типу колонки. По умолчанию колонку нельзя редактировать |
| `multiple` | `bool` | Отмечает колонку как множественную. По умолчанию — `false` |

Параметры вида колонки — `align`, `width`, `color`, `hint` и другие — описаны в статье [Грид main.ui.grid](../../../../../ui/main-ui-grid.md). В отличие от массива колонок компонента, параметр `editable` здесь не принимает массив. Для массива конструктор колонки выбрасывает `Bitrix\Main\ArgumentTypeException`.

## Примеры

**Пример.** Провайдер добавляет колонку `NOTE` только для вывода в HTML. При экспорте в Excel колонки нет:

```php
<?php
use Bitrix\Main\Grid\Column\Columns;
use Bitrix\Main\Grid\Column\DataProvider;
use Bitrix\Main\Grid\Column\Type;
use Bitrix\Main\Grid\Settings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitColumnsProvider extends DataProvider
{
    public function prepareColumns(): array
    {
        $columns = [
            'ID' => [
                'name' => 'ID',
                'type' => Type::INT,
                'sort' => 'ID',
                'necessary' => true,
            ],
            'TITLE' => [
                'name' => 'Title',
                'sort' => 'TITLE',
                'default' => true,
                'editable' => true,
            ],
        ];

        if ($this->getSettings()->isHtmlMode())
        {
            $columns['NOTE'] = ['name' => 'Note', 'default' => true];
        }

        return $this->createColumns($columns);
    }
}

$modes = [Settings::MODE_HTML, Settings::MODE_EXCEL];
foreach ($modes as $mode)
{
    $settings = new Settings(['ID' => 'demo_units_grid', 'MODE' => $mode]);
    $columns = new Columns(new DemoUnitColumnsProvider($settings));

    echo $mode . ': ' . implode(', ', array_keys($columns->getColumns())) . PHP_EOL;
}
```

Код выведет строки `html: ID, TITLE, NOTE` и `excel: ID, TITLE`.

## Смотрите также

- [Grid\Column\Columns](../columns/index.md)
- [Grid\Settings](../../settings/index.md)
- [Grid\Grid](../../grid/index.md)
- [Грид main.ui.grid](../../../../../ui/main-ui-grid.md)
