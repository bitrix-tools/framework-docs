---
title: Получить тип фильтра ActionAccess::getType
description: Метод ActionAccess::getType возвращает тип EnablePrefilter — фильтр проверки прав дополняет префильтры действия, а не заменяет их.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ActionAccess::getType` возвращает тип фильтра атрибута. Метод реализует [FilterAttributeInterface::getType](../../filter-attribute-interface/get-type.md).

Сигнатура метода в классе `Bitrix\Main\Engine\ActionFilter\Attribute\Access\ActionAccess`:

```php
public function getType(): FilterType
```

## Возвращаемое значение

Метод всегда возвращает `FilterType::EnablePrefilter`. Конструктор контроллера кладет фильтр атрибута в ключ настроек `+prefilters`, и фильтр дополняет префильтры действия.

## Особенности

- Тип нельзя сменить аргументом атрибута. Фильтры по умолчанию — проверка аутентификации, HTTP-метода и CSRF-токена — сохраняются. Чтобы заменить их, добавьте над методом атрибут `Rule\Prefilters` с нужным набором.
- Если указать атрибут над методом несколько раз, все фильтры попадают в один список `+prefilters` в порядке записи атрибутов.

## Примеры

**Пример.** У метода `exportAction` два атрибута `ActionAccess` с разными правами. Код выводит, сколько фильтров попало в ключ `+prefilters`:

```php
<?php
use Bitrix\Main\Engine\ActionFilter\Attribute\Access\ActionAccess;
use Bitrix\Main\Engine\Controller;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoReportController extends Controller
{
    #[ActionAccess('demo_report_view')]
    #[ActionAccess('demo_report_export')]
    public function exportAction()
    {
        return 'report';
    }
}

$config = (new DemoReportController())->getConfigurationOfActions();

echo count($config['export']['+prefilters']);
```

Код выведет `2`.

## Смотрите также

- [ActionAccess::getFilters](get-filters.md)
- [FilterAttributeInterface::getType](../../filter-attribute-interface/get-type.md)
