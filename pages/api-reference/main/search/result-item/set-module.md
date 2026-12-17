---
title: Задать модуль элемента ResultItem::setModule
description: Метод ResultItem::setModule задает идентификатор модуля элемента результата поиска. Если модуль не задан, его задает метод SearchAction::run.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultItem::setModule` задает идентификатор модуля, который нашел элемент. В JSON модуль попадает в ключ `module`.

Задавать модуль необязательно. Метод [SearchAction::run](../search-action/run.md) сам задает модуль контроллера элементам, у которых модуль не задан. Задайте модуль, если элемент относится к другому модулю.

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
public function setModule($module)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| module\* | `string` | Задает идентификатор модуля, например `vendor.example`. Метод не проверяет, установлен ли модуль |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает тот же объект `ResultItem`, чтобы продолжить цепочку вызовов.

## Примеры

**Пример.** Действие поиска возвращает два элемента. Модуль задан только у второго:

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
            new ResultItem('Kilogram', '/units/kg/'),
            (new ResultItem('Meter', '/units/m/'))->setModule('vendor.example'),
        ];
    }
}

$controller = (new Controller())->setSourceParametersList([['searchQuery' => 'unit']]);
$result = (new UnitSearchAction('search', $controller))->runWithSourceParametersList();

foreach ($result['items'] as $item)
{
    echo $item->getTitle() . ' — ' . $item->getModule() . PHP_EOL;
}
```

Код выведет:

```text
Kilogram — main
Meter — vendor.example
```

Первому элементу модуль задал метод `run`. Контроллер в примере — базовый класс `Controller` главного модуля.

## Смотрите также

- [ResultItem::getModule](get-module.md)
- [SearchAction::run](../search-action/run.md)
