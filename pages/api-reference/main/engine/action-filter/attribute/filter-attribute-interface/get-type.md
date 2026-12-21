---
title: Получить тип фильтров атрибута FilterAttributeInterface::getType
description: Метод FilterAttributeInterface::getType возвращает тип фильтров атрибута — вариант перечисления FilterType, значение которого становится ключом настроек действия контроллера.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FilterAttributeInterface::getType` возвращает тип фильтров атрибута. Значение типа становится ключом настроек действия, под которым конструктор контроллера кладет фильтры из [getFilters](get-filters.md).

Сигнатура метода в интерфейсе `Bitrix\Main\Engine\ActionFilter\Attribute\FilterAttributeInterface`:

```php
public function getType(): FilterType;
```

## Возвращаемое значение

Метод возвращает вариант перечисления `Bitrix\Main\Engine\ActionFilter\FilterType`.

| Вариант | Ключ настроек | Что делают фильтры атрибута |
| --- | --- | --- |
| `Prefilter` | `prefilters` | Заменяют префильтры по умолчанию |
| `Postfilter` | `postfilters` | Заменяют постфильтры по умолчанию |
| `Filter` | `filters` | Заменяют и префильтры, и постфильтры по умолчанию |
| `EnablePrefilter` | `+prefilters` | Добавляются в конец префильтров |
| `EnablePostfilter` | `+postfilters` | Добавляются в конец постфильтров |
| `EnableFilter` | `+filters` | Добавляются в конец префильтров и постфильтров |
| `DisablePrefilter` | `-prefilters` | Убирают префильтры указанных классов |
| `DisablePostfilter` | `-postfilters` | Убирают постфильтры указанных классов |
| `DisableFilter` | `-filters` | Убирают префильтры и постфильтры указанных классов |

Ключи работают так же, как в методе [configureActions](../../../controller/configure-actions.md) контроллера.

## Особенности

- Метод `isNegative` перечисления возвращает `true` для трех вычитающих типов `DisablePrefilter`, `DisablePostfilter` и `DisableFilter`. Готовые атрибуты отдельных фильтров по результату `isNegative` решают, вернуть из `getFilters` объект фильтра или имя класса.
- Тип `Filter` нельзя совмещать с типами `Prefilter` и `Postfilter` в одном действии. При таком сочетании конструктор контроллера выбрасывает `Bitrix\Main\Engine\Exception\ActionConfigurationException` с текстом `filters cannot be combined with prefilters or postfilters`.
- Атрибуты одного типа над одним методом не заменяют друг друга. Конструктор объединяет их фильтры в один список.

## Примеры

**Пример.** Атрибут `DemoNoCsrf` убирает проверку CSRF-токена. Атрибут принимает тип аргументом и по результату метода `isNegative` решает, что вернуть из `getFilters`. Код выводит настройки действия, которые собрал контроллер:

```php
<?php
use Bitrix\Main\Engine\ActionFilter\Attribute\FilterAttributeInterface;
use Bitrix\Main\Engine\ActionFilter\Csrf;
use Bitrix\Main\Engine\ActionFilter\FilterType;
use Bitrix\Main\Engine\Controller;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

#[Attribute(Attribute::TARGET_METHOD)]
final class DemoNoCsrf implements FilterAttributeInterface
{
    public function __construct(
        private readonly FilterType $type = FilterType::DisablePrefilter,
    )
    {
    }

    public function getFilters(): array
    {
        return $this->type->isNegative() ? [Csrf::class] : [new Csrf()];
    }

    public function getType(): FilterType
    {
        return $this->type;
    }
}

final class DemoUnitController extends Controller
{
    #[DemoNoCsrf]
    public function viewAction()
    {
        return [];
    }
}

$config = (new DemoUnitController())->getConfigurationOfActions();

foreach ($config['view'] as $type => $filters)
{
    echo $type . ' ' . implode(', ', $filters) . PHP_EOL;
}
```

Код выведет `-prefilters Bitrix\Main\Engine\ActionFilter\Csrf`.

## Смотрите также

- [FilterAttributeInterface::getFilters](get-filters.md)
- [Controller::configureActions](../../../controller/configure-actions.md)
- [Дополняющие и вычитающие фильтры](../../../../../../framework/pre-post-filters.md#filter-modifiers)
