---
title: FilterAttributeInterface — атрибут фильтров действия
description: Интерфейс Bitrix\Main\Engine\ActionFilter\Attribute\FilterAttributeInterface описывает PHP-атрибут метода действия, который добавляет фильтры к настройкам действия контроллера.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\ActionFilter\Attribute`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `FilterAttributeInterface` описывает PHP-атрибут, который настраивает фильтры действия прямо у метода действия. Такой атрибут заменяет запись о действии в методе [configureActions](../../../controller/configure-actions.md) контроллера.

Атрибут сообщает контроллеру, какие фильтры подключить и в какой ключ настроек их положить — `prefilters`, `+prefilters`, `-filters` и другие. Готовые атрибуты из пространства имен `Bitrix\Main\Engine\ActionFilter\Attribute\Rule` и атрибут [ActionAccess](../access/action-access/index.md) реализуют этот интерфейс. Реализуйте его сами, если одна и та же настройка фильтров повторяется в нескольких действиях. Такой атрибут собирает настройку в одном классе.

Подробнее об атрибутах фильтров — в разделе [Атрибуты фильтров](../../../../../../framework/pre-post-filters.md#filter-attributes) статьи о префильтрах и постфильтрах.

## Методы интерфейса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getFilters](get-filters.md) | Возвращает фильтры атрибута | |
| [getType](get-type.md) | Возвращает тип фильтров — ключ настроек действия | |

## Как контроллер читает атрибуты {#reader}

Конструктор контроллера [Controller](../../../controller/index.md) читает атрибуты, когда собирает настройки действий. Для этого ядро использует служебные классы `Bitrix\Main\Engine\Configurator` и `Bitrix\Main\Engine\ActionFilter\Attribute\AttributeReader`.

1. Конструктор перебирает публичные методы контроллера с суффиксом `Action` и пропускает методы без атрибутов фильтров.
2. У каждого атрибута, класс которого реализует `FilterAttributeInterface`, конструктор создает объект атрибута и вызывает у него методы [getType](get-type.md) и [getFilters](get-filters.md).
3. Значение типа становится ключом настроек действия, например `+prefilters`. Конструктор объединяет фильтры атрибутов одного типа в один список в порядке записи атрибутов над методом.
4. Конструктор кладет готовые настройки в общий массив под именем действия. Метод [getConfigurationOfActions](../../../controller/get-configuration-of-actions.md) возвращает этот массив.

Дальше настройки из атрибутов работают так же, как ключи из `configureActions`. Ключ `prefilters` заменяет фильтры по умолчанию, ключ `+prefilters` дополняет их, ключ `-prefilters` убирает фильтры указанных классов. Подробнее о порядке применения ключей — на странице [configureActions](../../../controller/configure-actions.md).

Ограничения:

- Для одного действия используйте один способ настройки. Если действие есть и в `configureActions`, и у метода с атрибутами, конструктор выбрасывает `Bitrix\Main\Engine\Exception\ActionConfigurationException` с текстом `Invalid configuration of actions. Configuration is multiple`. Конструктор сравнивает имена действий без учета регистра.
- Если настройки действия есть и в обработчиках события `onBuildActions`, и в атрибутах метода, контроллер берет настройки из атрибутов.
- Конструктор контроллера читает атрибуты только у методов самого контроллера. У методов класса компонента атрибуты не действуют. Контроллер компонента `Bitrix\Main\Engine\Component\ComponentController` берет настройки из метода `configureActions` компонента и из обработчиков события `onBuildActions`.

## Как написать свой атрибут {#extend}

1. Объявите класс с атрибутом PHP `#[Attribute(Attribute::TARGET_METHOD)]` и реализуйте `FilterAttributeInterface`. Без `#[Attribute]` конструктор контроллера завершится ошибкой PHP `Error` с текстом `Attempting to use non-attribute class`.
2. Если атрибут нужно указывать над методом несколько раз, добавьте флаг `Attribute::IS_REPEATABLE`. Без флага повтор атрибута тоже завершится ошибкой `Error`.
3. В методе [getType](get-type.md) верните вариант перечисления `Bitrix\Main\Engine\ActionFilter\FilterType`.
4. В методе [getFilters](get-filters.md) верните фильтры. Для наборов и дополнений это объекты наследников [Base](../../base/index.md), для вычитающих типов `-prefilters`, `-postfilters` и `-filters` — имена классов.

Аргументы атрибута PHP передает в его конструктор. В записи атрибута можно создать объект через `new`, но в PHP до версии 8.5 нельзя передать замыкание. Фильтр-замыкание верните из метода `getFilters`. Контроллер обернет такое замыкание в фильтр так же, как замыкание из `configureActions`.

## Примеры

**Пример.** Атрибут `DemoReadOnly` задает действию собственный набор из одного фильтра [HttpMethod](../../http-method/index.md). Набор заменяет фильтры по умолчанию, поэтому действие доступно гостям, но принимает только GET-запрос. Код выполняет действие с POST-запросом и выводит код ошибки:

```php
<?php
use Bitrix\Main\Engine\ActionFilter\Attribute\FilterAttributeInterface;
use Bitrix\Main\Engine\ActionFilter\FilterType;
use Bitrix\Main\Engine\ActionFilter\HttpMethod;
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

#[Attribute(Attribute::TARGET_METHOD)]
final class DemoReadOnly implements FilterAttributeInterface
{
    public function getFilters(): array
    {
        return [new HttpMethod([HttpMethod::METHOD_GET])];
    }

    public function getType(): FilterType
    {
        return FilterType::Prefilter;
    }
}

final class DemoUnitController extends Controller
{
    #[DemoReadOnly]
    public function listAction()
    {
        return ['units' => ['kg', 'g']];
    }
}

$request = new HttpRequest(
    new Server(['REQUEST_METHOD' => 'POST'] + $_SERVER),
    [],
    [],
    [],
    []
);

$controller = new DemoUnitController($request);
var_dump($controller->run('list', []));

foreach ($controller->getErrors() as $error)
{
    echo $error->getCode() . PHP_EOL;
}

echo implode(', ', array_keys($controller->getConfigurationOfActions()['list']));
```

Код выведет `NULL`, `invalid_http_method` и `prefilters`.

Фильтр `HttpMethod` остановил POST-запрос. Настройки действия `list` содержат один ключ `prefilters` — его вернул метод `getType` атрибута.

## Смотрите также

- [ActionAccess](../access/action-access/index.md)
- [Base](../../base/index.md)
- [Controller::configureActions](../../../controller/configure-actions.md)
- [Controller::getConfigurationOfActions](../../../controller/get-configuration-of-actions.md)
- [Префильтры и постфильтры](../../../../../../framework/pre-post-filters.md)
