---
title: Получить фильтры атрибута FilterAttributeInterface::getFilters
description: Метод FilterAttributeInterface::getFilters возвращает фильтры, которые атрибут добавляет к настройкам действия контроллера, — объекты фильтров или имена их классов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FilterAttributeInterface::getFilters` возвращает фильтры атрибута. Конструктор контроллера кладет их в настройки действия под ключом, который вернул метод [getType](get-type.md).

Сигнатура метода в интерфейсе `Bitrix\Main\Engine\ActionFilter\Attribute\FilterAttributeInterface`:

```php
public function getFilters(): array;
```

## Возвращаемое значение

Метод возвращает массив фильтров. Что класть в массив, зависит от типа атрибута:

| Тип из [getType](get-type.md) | Элементы массива |
| --- | --- |
| `Prefilter`, `Postfilter`, `Filter` | Объекты наследников [Base](../../base/index.md) или замыкания. Набор заменяет фильтры по умолчанию |
| `EnablePrefilter`, `EnablePostfilter`, `EnableFilter` | Объекты наследников `Base` или замыкания. Контроллер добавит их в конец набора |
| `DisablePrefilter`, `DisablePostfilter`, `DisableFilter` | Имена классов фильтров, например `Csrf::class`. Контроллер уберет из набора фильтры этих классов и их наследников |

Готовые атрибуты отдельных фильтров, например `Rule\Csrf`, возвращают имя класса для вычитающего типа и объект фильтра для остальных типов.

## Особенности

- Конструктор контроллера вызывает метод один раз для каждого атрибута у каждого метода действия. Конструктор объединяет фильтры атрибутов одного типа в один список в порядке записи атрибутов.
- Если в списке `prefilters`, `postfilters`, `filters` или `+filters` есть элемент, который не наследует `Base` и не замыкание, конструктор контроллера выбрасывает `Bitrix\Main\Engine\Exception\ActionConfigurationException` с текстом `Filter has to be subclass of Bitrix\Main\Engine\ActionFilter\Base`.
- Контроллер оборачивает замыкание в служебный фильтр `Bitrix\Main\Engine\ActionFilter\ClosureWrapper`.

## Примеры

**Пример.** Атрибут `Rule\CloseSession` добавляет фильтр закрытия сессии, атрибут `Rule\Csrf` с типом `DisablePrefilter` убирает проверку CSRF-токена. Код читает атрибуты метода действия так же, как контроллер, и выводит тип и фильтры каждого атрибута:

```php
<?php
use Bitrix\Main\Engine\ActionFilter\Attribute\FilterAttributeInterface;
use Bitrix\Main\Engine\ActionFilter\Attribute\Rule;
use Bitrix\Main\Engine\ActionFilter\FilterType;
use Bitrix\Main\Engine\Controller;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitController extends Controller
{
    #[Rule\CloseSession]
    #[Rule\Csrf(type: FilterType::DisablePrefilter)]
    public function viewAction()
    {
        return ['units' => ['kg', 'g']];
    }
}

$method = new ReflectionMethod(DemoUnitController::class, 'viewAction');
$attributes = $method->getAttributes(FilterAttributeInterface::class, ReflectionAttribute::IS_INSTANCEOF);

foreach ($attributes as $reflectionAttribute)
{
    $attribute = $reflectionAttribute->newInstance();

    foreach ($attribute->getFilters() as $filter)
    {
        echo $attribute->getType()->value . ' ' . (is_object($filter) ? get_class($filter) : $filter) . PHP_EOL;
    }
}
```

Код выведет две строки.

```text
+prefilters Bitrix\Main\Engine\ActionFilter\CloseSession
-prefilters Bitrix\Main\Engine\ActionFilter\Csrf
```

Первый атрибут вернул объект фильтра, второй — имя класса.

## Смотрите также

- [FilterAttributeInterface::getType](get-type.md)
- [Base](../../base/index.md)
- [Controller::getConfigurationOfActions](../../../controller/get-configuration-of-actions.md)
