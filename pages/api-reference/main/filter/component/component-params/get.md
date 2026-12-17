---
title: Получить параметры компонента ComponentParams::get
description: Статический метод ComponentParams::get создает объект по фильтру и возвращает массив параметров компонента main.ui.filter.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ComponentParams::get` создает объект [ComponentParams](index.md) по фильтру и сразу возвращает параметры компонента. Метод вызывает [getParams](get-params.md) с переданными дополнительными параметрами.

Сигнатура метода в классе `Bitrix\Main\Filter\Component\ComponentParams`:

```php
public static function get(Filter $filter, array $additionalParams = []): array
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| filter\* | `Bitrix\Main\Filter\Filter` | Задает фильтр, из которого метод берет идентификатор и поля |
| additionalParams | `array` | Задает параметры компонента, которые дополняют значения по умолчанию. Ключи с тем же именем перекрывают значения метода [getParams](get-params.md). Если фильтр используется с гридом, передайте `GRID_ID`. По умолчанию — пустой массив |

## Возвращаемое значение

Метод возвращает массив параметров компонента `bitrix:main.ui.filter`. Состав и значения ключей описаны у [getParams](get-params.md).

## Особенности

Метод создает новый объект при каждом вызове и не переиспользует его между вызовами.

Если фильтр используется с гридом, в `$additionalParams` передают `GRID_ID`. Об этом сказано в докблоке метода [getParams](get-params.md).

## Примеры

**Пример.** Код получает фильтр пользователей и собирает параметры компонента. Метод передает грид и тему, поэтому `GRID_ID` попадает в результат, а `THEME` перекрывает значение по умолчанию:

```php
<?php
use Bitrix\Main\Filter\Component\ComponentParams;
use Bitrix\Main\Filter\Factory;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$filter = Factory::createEntityFilter('USER', ['ID' => 'cowork_users']);

$defaults = ComponentParams::get($filter);
$params = ComponentParams::get($filter, [
    'GRID_ID' => 'cowork_users_grid',
    'THEME' => 'BORDER',
]);

echo 'Ключи: ' . implode(', ', array_keys($params)) . PHP_EOL;
echo 'FILTER_ID: ' . $params['FILTER_ID'] . PHP_EOL;
echo 'GRID_ID: ' . $params['GRID_ID'] . PHP_EOL;
echo 'THEME по умолчанию: ' . $defaults['THEME'] . PHP_EOL;
echo 'THEME переданный: ' . $params['THEME'] . PHP_EOL;
```

Код выведет:

```text
Ключи: GRID_ID, THEME, FILTER_ID, FILTER, FILTER_PRESETS, ENABLE_LABEL, CONFIG
FILTER_ID: cowork_users
GRID_ID: cowork_users_grid
THEME по умолчанию: LIGHT
THEME переданный: BORDER
```

## Смотрите также

- [ComponentParams::getParams](get-params.md)
- [Factory::createEntityFilter](../../factory/create-entity-filter.md)
- [Filter::getID](../../filter/get-id.md)
