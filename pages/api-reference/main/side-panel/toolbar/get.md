---
title: Получить панель Toolbar::get
description: Метод Toolbar::get возвращает панель свернутых слайдеров по контексту и пользователю или null, если панели нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Toolbar::get` ищет панель по контексту и пользователю. Метод не создает новую панель — для этого вызовите [getOrCreate](get-or-create.md).

Сигнатура метода в классе `Bitrix\Main\SidePanel\Toolbar`:

```php
public static function get(string $context, int $userId = 0): ?static
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| context\* | `string` | Задает контекст панели. Метод приводит его к нижнему регистру |
| userId | `int` | Задает идентификатор пользователя — владельца панели. По умолчанию — `0`. Если значение не больше нуля, метод берет текущего пользователя |

## Возвращаемое значение

Метод возвращает:

- объект `Toolbar`, если панель есть,
- `null`, если панели нет.

## Особенности

- Метод кеширует результат на 3600 секунд. Если панели нет, метод кеширует отметку об этом.
- Метод не проверяет длину и символы контекста. Для недопустимого значения он возвращает `null`.
- При каждом вызове метод создает новый объект. Объект, который код получил раньше, не обновляется после изменения панели. Чтобы прочитать новое состояние, вызовите `get` еще раз.
- Метод не проверяет права. Если идентификатор пользователя приходит из запроса, сначала выполните проверку из раздела [Права доступа](index.md#access).

## Примеры

**Пример.** Код ищет панель до создания и после него. Регистр контекста не влияет на поиск. В конце код удаляет элементы и запись панели:

```php
<?php
use Bitrix\Main\SidePanel\Toolbar;
use Bitrix\Main\SidePanel\ToolbarTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

// Идентификатор существующего пользователя
$userId = 1;

var_dump(Toolbar::get('demo_api_units', $userId) === null);

$toolbar = Toolbar::getOrCreate('demo_api_units', $userId);

try
{
    $found = Toolbar::get('Demo_API_Units', $userId);

    var_dump($found->getId() === $toolbar->getId());
}
finally
{
    // Удаляем запись панели и ее кеш
    ToolbarTable::delete($toolbar->getId());
    $toolbar->clearToolbarCache();
}
```

Код выведет:

```text
bool(true)
bool(true)
```

## Смотрите также

- [Toolbar::getOrCreate](get-or-create.md)
- [Toolbar::clearToolbarCache](clear-toolbar-cache.md)
- [Контекст и пользователь](index.md#context)
