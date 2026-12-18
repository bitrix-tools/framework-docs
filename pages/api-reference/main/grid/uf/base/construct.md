---
title: Создать объект колонок пользовательских полей Base::__construct
description: Конструктор Grid\Uf\Base принимает идентификатор объекта пользовательских полей, колонки которого нужно добавить в грид.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Base::__construct` создает объект для пользовательских полей указанного объекта. Метод [addUFHeaders](add-uf-headers.md) добавляет колонки полей в грид.

Сигнатура метода в классе `Bitrix\Main\Grid\Uf\Base`:

```php
public function __construct($entityTypeId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| entityTypeId\* | `string` | Задает идентификатор объекта пользовательских полей, например `USER`. Для ORM-класса передайте результат его метода `getUfId` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Особенности

Конструктор сохраняет идентификатор в защищенное свойство `$entityTypeId` и не проверяет его. Если у объекта нет пользовательских полей, метод [addUFHeaders](add-uf-headers.md) не меняет массив колонок.

## Примеры

**Пример.** Код создает объект для идентификатора `DEMO_API_UNIT`, у которого нет пользовательских полей, и добавляет колонки:

```php
<?php
use Bitrix\Main\Grid\Uf\Base;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$columns = [
    'ID' => ['id' => 'ID', 'name' => 'ID', 'default' => true],
    'TITLE' => ['id' => 'TITLE', 'name' => 'Title', 'default' => true],
];

$ufColumns = new Base('DEMO_API_UNIT');
$ufColumns->addUFHeaders($columns);

echo implode(', ', array_keys($columns));
```

Код выведет `ID, TITLE`.

Массив колонок не изменился, потому что у объекта `DEMO_API_UNIT` нет пользовательских полей.

## Смотрите также

- [Base::addUFHeaders](add-uf-headers.md)
- [Grid\Uf\User](../user/index.md)
