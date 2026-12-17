---
title: Получить параметры объекта ComponentParams::getParams
description: Метод ComponentParams::getParams возвращает массив параметров компонента main.ui.filter. Дополнительные параметры перекрывают значения по умолчанию.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ComponentParams::getParams` возвращает массив параметров компонента `bitrix:main.ui.filter`. Метод дополняет переданный массив значениями по умолчанию и берет идентификатор и поля из фильтра.

Сигнатура метода в классе `Bitrix\Main\Filter\Component\ComponentParams`:

```php
public function getParams(array $additionalParams = []): array
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| additionalParams | `array` | Задает параметры компонента, которые дополняют значения по умолчанию. Ключи с тем же именем перекрывают значения по умолчанию. Если фильтр используется с гридом, передайте `GRID_ID`. По умолчанию — пустой массив |

## Возвращаемое значение

Метод возвращает ассоциативный массив параметров компонента. Значения по умолчанию:

#|
|| Ключ | Описание ||
|| FILTER_ID<br>`string` | Идентификатор фильтра из [Filter::getID](../../filter/get-id.md) ||
|| FILTER<br>`array` | Поля фильтра из [Filter::getFieldArrays](../../filter/get-field-arrays.md) ||
|| FILTER_PRESETS<br>`array` | Пресеты фильтра. По умолчанию — пустой массив ||
|| ENABLE_LABEL<br>`bool` | Признак показа подписи фильтра. По умолчанию — `true` ||
|| THEME<br>`string` | Тема оформления. По умолчанию — значение константы `LIGHT` класса `Bitrix\Main\UI\Filter\Theme` ||
|| CONFIG<br>`array` | Настройки компонента. По умолчанию — массив с ключом `AUTOFOCUS` со значением `false` ||
|#

## Особенности

Метод объединяет массивы оператором `+`. Ключи из `$additionalParams` имеют приоритет, значения по умолчанию добавляются только для отсутствующих ключей.

Объединение не рекурсивное. Если передать ключ `CONFIG`, его значение полностью заменит массив по умолчанию, а не дополнит его. Ключ `AUTOFOCUS` из значения по умолчанию в этом случае не сохранится.

Если фильтр используется с гридом, в `$additionalParams` передают `GRID_ID`. Это указано в докблоке метода.

## Примеры

**Пример.** Код передает грид и тему, выводит ключи результата и показывает, что тема из аргумента заменяет значение по умолчанию:

```php
<?php
use Bitrix\Main\Filter\Component\ComponentParams;
use Bitrix\Main\Filter\Factory;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$filter = Factory::createEntityFilter('USER', ['ID' => 'cowork_users']);
$componentParams = new ComponentParams($filter);

$defaults = $componentParams->getParams();
$params = $componentParams->getParams([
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

- [ComponentParams::get](get.md)
- [Filter::getFieldArrays](../../filter/get-field-arrays.md)
- [Filter::getID](../../filter/get-id.md)
