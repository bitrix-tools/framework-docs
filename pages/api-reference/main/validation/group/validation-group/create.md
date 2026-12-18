---
title: Создать группу проверки ValidationGroup::create
description: Метод ValidationGroup::create создает группу из null, строки, элемента перечисления или объекта Stringable. Метод возвращает объект ValidationGroup без изменений, а для другого типа выбрасывает ArgumentException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ValidationGroup::create` создает объект группы проверки. Сервис [ValidationService](../../validation-service/index.md) тоже создает группы этим методом.

Сигнатура метода в классе `Bitrix\Main\Validation\Group\ValidationGroup`:

```php
public static function create(mixed $value = null): self
```

## Параметры

#|
|| Параметр | Тип | Описание ||
|| value | `mixed` | Задает группу. Допустимые значения:

- `null` — пустая группа,
- строка с именем группы,
- элемент перечисления `enum`,
- объект `Stringable`,
- объект `ValidationGroup`.

По умолчанию — `null` ||
|#

## Возвращаемое значение

Метод возвращает объект `ValidationGroup`. Если в `value` передали объект `ValidationGroup`, метод возвращает этот же объект, а не копию.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Код передал в `value` значение другого типа, например число, логическое значение или массив. Сообщение — `Invalid validation group value type`, параметр — `value` |

## Особенности

- Метод не приводит число к строке. Группу `5` передавайте строкой `'5'`.
- Конструктор класса проверяет тип мягче. В файле без `declare(strict_types=1)` вызов `new ValidationGroup(5)` приводит число к строке без ошибки. Поэтому создавайте группу методом `create`.

## Примеры

**Пример.** Код создает группу из объекта `ValidationGroup` и пробует создать группу из числа:

```php
<?php
use Bitrix\Main\ArgumentException;
use Bitrix\Main\Validation\Group\ValidationGroup;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$group = ValidationGroup::create('update');
var_dump(ValidationGroup::create($group) === $group);

try
{
    ValidationGroup::create(5);
}
catch (ArgumentException $exception)
{
    echo $exception->getMessage() . PHP_EOL;
}
```

Код выведет:

```text
bool(true)
Invalid validation group value type
```

## Смотрите также

- [ValidationGroup::isEquals](is-equals.md)
- [ValidationService::validate](../../validation-service/validate.md)
