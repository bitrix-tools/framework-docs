---
title: Получить список полей для запроса Columns::getSelect
description: Метод Grid\Column\Columns::getSelect возвращает поля для параметра select по видимым колонкам и провайдерам грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Columns::getSelect` собирает поля, которые нужны колонкам грида. Передайте результат в параметр `select` метода `getList`. Одна колонка может читать несколько полей.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Columns`:

```php
public function getSelect(?array $columnIds = null, ?array $providers = null): array
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| columnIds | `array`, `null` | Задает идентификаторы колонок, поля которых нужны. Метод добавляет к ним обязательные колонки — колонки с признаком `necessary`. Для пустого массива метод возвращает поля только обязательных колонок. По умолчанию — `null`, метод берет все колонки |
| providers | `array`, `null` | Задает полные имена классов провайдеров, например `DemoUnitColumnsProvider::class`. Метод берет колонки только этих провайдеров. Для пустого массива возвращает пустой массив. По умолчанию — `null`, метод берет колонки всех провайдеров |

## Возвращаемое значение

Метод возвращает массив имен полей. Для каждой колонки метод добавляет поля из ее ключа `select`. Если ключ не задан, метод добавляет идентификатор колонки.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `ArgumentCountError` | Код передал аргумент `providers`, а провайдер вернул массив колонок со строковыми ключами. Например, такой массив возвращает метод `createColumns` |
| `ArgumentCountError` | В ключе `select` выбранной колонки есть строковые ключи, например псевдоним `['OWNER_NAME' => 'OWNER.NAME']` |
| `Error` | В ключе `select` выбранной колонки после строкового ключа идет элемент без ключа, например `['OWNER_NAME' => 'OWNER.NAME', 'OWNER_ID']` |

## Особенности

- Если передать аргумент `providers`, метод не добавляет обязательные колонки остальных провайдеров.
- Имя класса в `providers` должно точно совпадать с классом объекта провайдера. Имя родительского класса метод не учитывает.
- Метод пропускает идентификаторы, которых нет в коллекции.
- Метод не убирает повторы. Если две колонки читают одно поле, оно встретится в массиве дважды.

## Примеры

**Пример 1.** Код получает поля всех колонок, а затем поля колонки `TITLE` вместе с обязательной колонкой `ID`:

```php
<?php
use Bitrix\Main\Grid\Column\Columns;
use Bitrix\Main\Grid\Column\DataProvider;
use Bitrix\Main\Grid\Column\Type;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitColumnsProvider extends DataProvider
{
    public function prepareColumns(): array
    {
        return $this->createColumns([
            'ID' => [
                'name' => 'ID',
                'type' => Type::INT,
                'necessary' => true,
            ],
            'TITLE' => [
                'name' => 'Title',
                'default' => true,
                'editable' => true,
            ],
            'OWNER' => [
                'name' => 'Owner',
                'default' => true,
                'select' => ['OWNER_ID', 'OWNER_NAME'],
            ],
        ]);
    }
}

$columns = new Columns(new DemoUnitColumnsProvider());

echo implode(', ', $columns->getSelect()) . PHP_EOL;
echo implode(', ', $columns->getSelect(['TITLE']));
```

Код выведет `ID, TITLE, OWNER_ID, OWNER_NAME`, затем `ID, TITLE`.

**Пример 2.** Грид берет данные из двух таблиц. Код получает отдельный список полей для провайдера цен. Провайдеры возвращают колонки через `array_values`, чтобы в массиве не было строковых ключей:

```php
<?php
use Bitrix\Main\Grid\Column\Columns;
use Bitrix\Main\Grid\Column\DataProvider;
use Bitrix\Main\Grid\Column\Type;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoTitleColumnsProvider extends DataProvider
{
    public function prepareColumns(): array
    {
        return array_values(
            $this->createColumns([
                'ID' => ['name' => 'ID', 'type' => Type::INT, 'necessary' => true],
                'TITLE' => ['name' => 'Title'],
            ])
        );
    }
}

final class DemoPriceColumnsProvider extends DataProvider
{
    public function prepareColumns(): array
    {
        return array_values(
            $this->createColumns([
                'PRICE' => ['name' => 'Price', 'type' => Type::FLOAT],
                'CURRENCY' => ['name' => 'Currency'],
            ])
        );
    }
}

$columns = new Columns(
    new DemoTitleColumnsProvider(),
    new DemoPriceColumnsProvider()
);

echo implode(', ', $columns->getSelect(null, [DemoPriceColumnsProvider::class]));
```

Код выведет `PRICE, CURRENCY`.

## Смотрите также

- [Columns::getColumns](get-columns.md)
- [DataProvider::prepareColumns](../data-provider/prepare-columns.md)
- [Grid\Grid](../../grid/index.md)
