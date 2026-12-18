---
title: Grid\Uf\Base — колонки пользовательских полей в гриде
description: Класс Bitrix\Main\Grid\Uf\Base добавляет в массив колонок грида колонки пользовательских полей объекта — с названием, сортировкой, типом и настройками редактирования.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Uf`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Base` добавляет в грид колонки пользовательских полей объекта. Класс читает описания полей через менеджер полей `$USER_FIELD_MANAGER`. Для каждого поля, у которого включен показ в списке, класс строит описание колонки — название, сортировку, тип и настройки редактирования.

Описание колонки — массив с ключами `id`, `name`, `sort` и другими. Параметр `COLUMNS` компонента `main.ui.grid` принимает такие массивы.

Например, так модуль `catalog` добавляет поля документов склада в колонки грида:

```php
$gridUFManager = new \Bitrix\Main\Grid\Uf\Base(\Bitrix\Catalog\Document\Type\StoreDocumentArrivalTable::getUfId());
$gridUFManager->addUFHeaders($columns);
```

Для пользовательских полей пользователей есть наследник [Grid\Uf\User](../user/index.md). Он исключает служебные поля и выводит колонки без редактирования.

{% note warning "" %}

Описание колонки списка или флажка содержит в ключе `editable` массив вариантов. Конструктор класса колонки `Bitrix\Main\Grid\Column\Column` не принимает такой массив и выбрасывает `Bitrix\Main\ArgumentTypeException`. Если колонки грида создает [провайдер колонок](../../column/data-provider/index.md), замените массив в `editable` на `true` или `false`, прежде чем создавать колонку.

{% endnote %}

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает объект для пользовательских полей указанного объекта | |
| [addUFHeaders](add-uf-headers.md) | Добавляет в массив колонок описания колонок пользовательских полей | |

## Как изменить набор полей {#extend}

Класс рассчитан на наследование. Наследник может переопределить защищенные методы и свойства.

| Метод или свойство | Что делает | Если не переопределить |
| --- | --- | --- |
| Свойство `$userFieldsReserved` | Задает коды полей, которые метод [addUFHeaders](add-uf-headers.md) не выводит | Пустой массив. Метод выводит все поля |
| `getUserFieldsReserved()` | Возвращает коды исключенных полей | Возвращает свойство `$userFieldsReserved` |
| `postFilterFields(array $fields)` | Получает описания полей с кодами в ключах и возвращает их без исключенных полей | Удаляет поля с кодами из `getUserFieldsReserved` |
| `getEntityUFList()` | Возвращает описания полей объекта с кодами в ключах | Читает поля методом `$USER_FIELD_MANAGER->getUserFields` на текущем языке `LANGUAGE_ID` и пропускает их через `postFilterFields` |
| [addUFHeaders](add-uf-headers.md) | Строит описания колонок | Работает, как описано на странице метода. Наследник [User](../user/index.md) переопределяет этот метод |

Защищенное свойство `$entityTypeId` хранит идентификатор объекта, который передали в конструктор.

Чтобы исключить поля, задайте их коды в свойстве `$userFieldsReserved`. Чтобы взять описания полей из другого источника, переопределите `getEntityUFList`. Вызовите в нем метод `postFilterFields`. Без этого вызова исключения не сработают.

{% note warning "" %}

Базовый метод `getEntityUFList` хранит описания полей до конца хита в статической переменной с ключом — идентификатором объекта. Кеш общий для `Base` и всех наследников, которые не переопределяют `getEntityUFList`. Метод удаляет исключенные поля только при первом чтении. Если код сначала создал `Base` для объекта `USER`, объект [User](../user/index.md) получит список без исключений, и наоборот.

{% endnote %}

## Примеры

**Пример.** Наследник берет описания полей из массива, а не из базы данных. Так пример не зависит от полей вашего сайта. Наследник исключает из колонок поле `UF_DEMO_SECRET`:

```php
<?php
use Bitrix\Main\Grid\Uf\Base;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitUfColumns extends Base
{
    protected $userFieldsReserved = ['UF_DEMO_SECRET'];

    protected function getEntityUFList()
    {
        return $this->postFilterFields([
            'UF_DEMO_WEIGHT' => self::describe('double', 'double', 'Weight'),
            'UF_DEMO_SECRET' => self::describe('string', 'string', 'Secret'),
        ]);
    }

    private static function describe(string $type, string $baseType, string $label): array
    {
        return [
            'SHOW_IN_LIST' => 'Y',
            'EDIT_IN_LIST' => 'Y',
            'MULTIPLE' => 'N',
            'MANDATORY' => 'N',
            'LIST_COLUMN_LABEL' => $label,
            'EDIT_FORM_LABEL' => $label,
            'USER_TYPE' => [
                'USER_TYPE_ID' => $type,
                'BASE_TYPE' => $baseType,
            ],
        ];
    }
}

$columns = [
    'ID' => ['id' => 'ID', 'name' => 'ID', 'default' => true],
];

(new DemoUnitUfColumns('DEMO_API_UNIT'))->addUFHeaders($columns);

echo implode(', ', array_keys($columns));
```

Код выведет `ID, UF_DEMO_WEIGHT`.

## Смотрите также

- [Grid\Uf\User](../user/index.md)
- [Grid\Column\DataProvider](../../column/data-provider/index.md)
- [UserFieldTable](../../../user-field-table/index.md)
- [Пользовательские поля](../../../../../cms-basics/userfields.md)
