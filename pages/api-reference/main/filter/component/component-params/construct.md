---
title: Создать объект параметров ComponentParams::__construct
description: Конструктор ComponentParams принимает объект Filter и сохраняет его для сборки параметров компонента main.ui.filter.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `ComponentParams::__construct` создает объект, который собирает параметры компонента `bitrix:main.ui.filter` из объекта [Filter](../../filter/index.md). Объект хранит фильтр и отдает параметры методом [getParams](get-params.md).

Сигнатура метода в классе `Bitrix\Main\Filter\Component\ComponentParams`:

```php
public function __construct(Filter $filter)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| filter\* | `Bitrix\Main\Filter\Filter` | Задает фильтр, из которого объект берет идентификатор и поля. Конструктор сохраняет его в свойство `$filter` |

## Особенности

Конструктор сохраняет фильтр в свойство `$filter`. Идентификатор и поля объект получает при вызове [getParams](get-params.md).

## Примеры

**Пример.** Код создает фильтр пользователей и объект параметров, затем выводит идентификатор фильтра из результата:

```php
<?php
use Bitrix\Main\Filter\Component\ComponentParams;
use Bitrix\Main\Filter\Factory;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$filter = Factory::createEntityFilter('USER', ['ID' => 'cowork_users']);
$componentParams = new ComponentParams($filter);
$params = $componentParams->getParams();

echo $params['FILTER_ID'];
```

Код выведет `cowork_users`.

## Смотрите также

- [ComponentParams::get](get.md)
- [ComponentParams::getParams](get-params.md)
- [Filter::getID](../../filter/get-id.md)
