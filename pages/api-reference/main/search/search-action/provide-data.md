---
title: Вернуть найденные элементы SearchAction::provideData
description: Абстрактный метод SearchAction::provideData реализует наследник — метод ищет данные по строке поиска и возвращает элементы ResultItem.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SearchAction::provideData` ищет данные по строке поиска и возвращает найденные элементы. Метод абстрактный, его реализует наследник. Метод [run](run.md) вызывает `provideData` с подготовленной строкой поиска и возвращает результат в ключе `items`.

Сигнатура метода в классе `Bitrix\Main\Search\SearchAction`:

```php
abstract function provideData($searchQuery, ?array $options = null, ?PageNavigation $pageNavigation = null);
```

Метод объявлен без модификатора видимости, поэтому он публичный.

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| searchQuery\* | `string` | Содержит строку поиска после метода `prepareSearchQuery`. По умолчанию — без пробелов в начале и в конце. Если строка пустая или равна `0`, метод `run` не вызывает `provideData` |
| options | `array` или `null` | Содержит дополнительные условия поиска из параметра запроса `options` |
| pageNavigation | `Bitrix\Main\UI\PageNavigation` или `null` | Содержит [страницу результатов](../../ui/page-navigation/index.md). Используйте методы объекта `getLimit` и `getOffset`, чтобы ограничить выборку |

Тип `searchQuery` в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод должен вернуть массив или перебираемый объект с элементами [ResultItem](../result-item/index.md). Если ничего не найдено, верните пустой массив.

Значение другого типа приводит к исключению `Bitrix\Main\ArgumentTypeException` в методе `run`. Элемент, который не является объектом `ResultItem`, приводит к ошибке `TypeError`.

## Примеры

**Пример.** Действие ищет единицы измерения по названию и учитывает страницу результатов:

```php
<?php
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\Search\ResultItem;
use Bitrix\Main\Search\SearchAction;
use Bitrix\Main\UI\PageNavigation;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class UnitSearchAction extends SearchAction
{
    public function provideData($searchQuery, ?array $options = null, ?PageNavigation $pageNavigation = null)
    {
        $units = [
            'kg' => 'Kilogram',
            'g' => 'Gram',
            'mg' => 'Milligram',
            'm' => 'Meter',
        ];

        $found = array_filter(
            $units,
            static fn(string $title): bool => stripos($title, $searchQuery) !== false
        );

        if ($pageNavigation)
        {
            $found = array_slice($found, $pageNavigation->getOffset(), $pageNavigation->getLimit(), true);
        }

        $items = [];
        foreach ($found as $code => $title)
        {
            $items[] = (new ResultItem($title, '/units/' . $code . '/', $code))->setType('unit');
        }

        return $items;
    }
}

$pageNavigation = new PageNavigation('nav');
$pageNavigation->setPageSize(2);

$action = new UnitSearchAction('search', new Controller());

$result = $action->provideData('gram', null, $pageNavigation);

foreach ($result as $item)
{
    echo $item->getTitle() . PHP_EOL;
}
```

Код выведет:

```text
Kilogram
Gram
```

Третий подходящий элемент, `Milligram`, остался на второй странице.

## Смотрите также

- [SearchAction::run](run.md)
- [ResultItem](../result-item/index.md)
