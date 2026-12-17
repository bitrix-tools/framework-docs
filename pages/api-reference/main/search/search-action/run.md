---
title: Выполнить поиск SearchAction::run
description: Метод SearchAction::run готовит строку поиска, получает элементы от метода provideData и возвращает массив с ключами items и limits.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SearchAction::run` выполняет поиск и возвращает найденные элементы. Контроллер вызывает метод, когда клиент обращается к действию, и заполняет аргументы метода из параметров запроса.

Метод выполняет шаги по порядку:

1. Готовит строку поиска защищенным методом `prepareSearchQuery`. По умолчанию метод удаляет пробелы в начале и в конце строки.
2. Если строка пустая или равна `0`, возвращает пустые `items` и `limits` и не вызывает `provideData`.
3. Получает элементы методом [provideData](provide-data.md).
4. Заполняет модуль у элементов, у которых он не задан. Метод берет идентификатор модуля контроллера — каталог модуля, в котором лежит файл контроллера.
5. Получает данные для `limits` защищенным методом `provideLimits`.

Сигнатура метода в классе `Bitrix\Main\Search\SearchAction`:

```php
final public function run($searchQuery, ?array $options = null, ?PageNavigation $pageNavigation = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| searchQuery\* | `string` | Задает строку поиска. Контроллер берет значение из параметра запроса `searchQuery` |
| options | `array` или `null` | Задает дополнительные условия поиска, например область поиска. Контроллер берет значение из параметра запроса `options`. Метод передает массив в [provideData](provide-data.md) без изменений. По умолчанию — `null` |
| pageNavigation | `Bitrix\Main\UI\PageNavigation` или `null` | Задает [страницу результатов](../../ui/page-navigation/index.md). При HTTP-запросе контроллер создает объект сам по параметру адреса `nav`, например `nav=page-2-size-5`. Без параметра — первая страница по 20 элементов. По умолчанию — `null` |

Тип `searchQuery` в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает массив с ключами:

- `items` — значение, которое вернул метод `provideData`,
- `limits` — значение, которое вернул метод `provideLimits`. По умолчанию — пустой массив.

Контроллер преобразует элементы `ResultItem` в JSON методом [ResultItem::jsonSerialize](../result-item/json-serialize.md).

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentTypeException` | Метод `provideData` или `provideLimits` вернул значение, которое нельзя перебрать в цикле, например строку |
| `TypeError` | Метод `provideData` вернул элемент, который не является объектом `ResultItem` |

## Примеры

**Пример.** Код выполняет действие поиска с двумя строками. Вторая строка состоит из пробелов:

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
        return [
            new ResultItem('Kilogram', '/units/kg/', 'kg'),
        ];
    }
}

foreach (['  kilo ', '   '] as $searchQuery)
{
    $controller = (new Controller())->setSourceParametersList([['searchQuery' => $searchQuery]]);
    $action = new UnitSearchAction('search', $controller);

    echo json_encode($action->runWithSourceParametersList(), JSON_UNESCAPED_SLASHES) . PHP_EOL;
}
```

Код выведет:

```text
{"items":[{"id":"kg","type":null,"title":"Kilogram","module":"main","subTitle":null,"actions":[],"links":{"show":"/units/kg/"},"attributes":[]}],"limits":[]}
{"items":[],"limits":[]}
```

Контроллер в примере — базовый класс `Controller` главного модуля, поэтому у элемента модуль `main`.

## Смотрите также

- [SearchAction::provideData](provide-data.md)
- [ResultItem::setModule](../result-item/set-module.md)
- [Action::runWithSourceParametersList](../../engine/action/run-with-source-parameters-list.md)
