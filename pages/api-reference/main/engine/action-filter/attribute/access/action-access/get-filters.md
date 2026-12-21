---
title: Получить фильтр проверки прав ActionAccess::getFilters
description: Метод ActionAccess::getFilters возвращает массив из одного фильтра AccessCheck, который проверяет право на действие с аргументами атрибута.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ActionAccess::getFilters` возвращает фильтр проверки прав. Метод реализует [FilterAttributeInterface::getFilters](../../filter-attribute-interface/get-filters.md). Конструктор контроллера вызывает метод, когда читает атрибуты метода действия.

Сигнатура метода в классе `Bitrix\Main\Engine\ActionFilter\Attribute\Access\ActionAccess`:

```php
public function getFilters(): array
```

## Возвращаемое значение

Метод возвращает массив из одного объекта фильтра `Bitrix\Main\Engine\ActionFilter\AccessCheck`. Метод передает в конструктор фильтра аргументы атрибута `action`, `strategy` и `strategyArgs`.

## Особенности

- При каждом вызове метод создает новый объект фильтра.
- Фильтр `AccessCheck` наследует [Base](../../../base/index.md) и работает перед действием. Подробнее — в разделе [Как фильтр проверяет право](index.md#check).
- Метод не передает в фильтр два необязательных аргумента фильтра — HTTP-статус `403` при отказе и свой текст ошибки. Фильтр работает с их значениями по умолчанию — не меняет статус ответа и не задает свой текст ошибки. Подробнее об ошибке, которую фильтр сохраняет при отказе, — в разделе [Особенности](index.md#features).

## Примеры

**Пример.** Код создает атрибут и выводит класс фильтра и тип атрибута:

```php
<?php
use Bitrix\Main\Engine\ActionFilter\Attribute\Access\ActionAccess;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$attribute = new ActionAccess('demo_report_view');

foreach ($attribute->getFilters() as $filter)
{
    echo get_class($filter) . ' ' . $attribute->getType()->value;
}
```

Код выведет `Bitrix\Main\Engine\ActionFilter\AccessCheck +prefilters`.

## Смотрите также

- [ActionAccess::getType](get-type.md)
- [FilterAttributeInterface::getFilters](../../filter-attribute-interface/get-filters.md)
