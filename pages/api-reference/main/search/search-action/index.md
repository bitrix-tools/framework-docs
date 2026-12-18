---
title: SearchAction — действие поиска для контроллера
description: Абстрактный класс Bitrix\Main\Search\SearchAction — действие контроллера, которое принимает строку поиска и возвращает найденные элементы ResultItem. Наследник реализует метод provideData.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Search`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `SearchAction` — основа действия контроллера, которое ищет данные модуля по строке. Наследник только выбирает данные в методе [provideData](provide-data.md). Метод [run](run.md) готовит строку поиска, вызывает `provideData` и возвращает ответ в одном формате:

- `items` — найденные элементы [ResultItem](../result-item/index.md),
- `limits` — дополнительные данные ответа, по умолчанию пустой массив.

Подключите действие к контроллеру в методе `configureActions`. Ключ `class` в описании действия задает класс наследника. Клиент вызывает действие как любое действие контроллера и передает строку поиска в параметре `searchQuery`.

Подробнее о действиях — в статье [Контроллеры](../../../../framework/controllers.md).

## Что реализовать в наследнике {#extend}

Наследник обязан реализовать публичный метод [provideData](provide-data.md). Метод возвращает массив или перебираемый объект с элементами `ResultItem`.

Наследник может переопределить защищенные методы:

- `prepareSearchQuery($searchQuery)` — готовит строку поиска перед вызовом `provideData`. По умолчанию удаляет пробелы в начале и в конце строки. Если метод вернул ложное значение, например пустую строку, `0` или `null`, `run` не вызывает `provideData` и возвращает пустые `items` и `limits`.
- `provideLimits($searchQuery, ?array $options = null)` — возвращает данные для ключа `limits`. По умолчанию возвращает пустой массив. Результат должен быть массивом или перебираемым объектом.

Метод `run` объявлен как `final`, переопределить его нельзя.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [run](run.md) | Выполняет поиск и возвращает элементы | |
| [provideData](provide-data.md) | Возвращает найденные элементы. Реализует наследник | |

## Наследование

Класс наследует [Action](../../engine/action/index.md). Методы `Action` работают как в родителе.

## Примеры

**Пример.** Контроллер модуля подключает действие поиска единиц измерения под именем `search`:

```php
<?php
namespace Vendor\Example\Controller;

use Bitrix\Main\Engine\Controller;
use Bitrix\Main\Search\ResultItem;
use Bitrix\Main\Search\SearchAction;
use Bitrix\Main\UI\PageNavigation;

class UnitSearchAction extends SearchAction
{
    public function provideData($searchQuery, ?array $options = null, ?PageNavigation $pageNavigation = null)
    {
        $units = [
            'kg' => 'Kilogram',
            'g' => 'Gram',
            'm' => 'Meter',
        ];

        $items = [];
        foreach ($units as $code => $title)
        {
            if (stripos($title, $searchQuery) !== false)
            {
                $items[] = new ResultItem($title, '/units/' . $code . '/', $code);
            }
        }

        return $items;
    }
}

class Unit extends Controller
{
    public function configureActions()
    {
        return [
            'search' => [
                'class' => UnitSearchAction::class,
            ],
        ];
    }
}
```

Класс действия и контроллер в модуле размещайте в отдельных файлах. Здесь они рядом для краткости.

**Пример.** Код на JavaScript вызывает действие и выводит ответ в консоль:

```js
BX.ajax.runAction('vendor:example.Unit.search', {
    data: {
        searchQuery: 'gram',
    },
}).then((response) => {
    console.log(response.data);
});
```

Код выведет объект с ключами `items` и `limits`. В `items` будут два элемента — `Kilogram` и `Gram`. У каждого элемента в ключе `module` будет `vendor.example` — модуль, в каталоге которого лежит файл контроллера.

## Смотрите также

- [ResultItem](../result-item/index.md)
- [Action](../../engine/action/index.md)
- [Контроллеры](../../../../framework/controllers.md)
