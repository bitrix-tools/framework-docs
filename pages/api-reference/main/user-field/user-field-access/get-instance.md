---
title: Создать объект доступа UserFieldAccess::getInstance
description: Метод UserFieldAccess::getInstance читает из настроек модуля класс-наследник, подключает модуль и создает объект для проверки прав на пользовательские поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldAccess::getInstance` создает объект доступа по настройкам модуля. Модуль записывает в файл `.settings.php` имя своего класса-наследника, и метод создает объект этого класса.

Сигнатура метода в классе `Bitrix\Main\UserField\UserFieldAccess`:

```php
public static function getInstance(string $moduleId, ?int $userId = null): UserFieldAccess
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| moduleId\* | `string` | Код модуля, из настроек которого метод читает класс-наследник |
| userId | `int` | Идентификатор пользователя для проверки прав. По умолчанию — `null`, тогда конструктор наследника выбирает пользователя по умолчанию |

## Возвращаемое значение

Объект класса-наследника, созданный с переданным `$userId`. Если `$userId` равен `null`, конструктор наследника определяет пользователя сам.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ObjectNotFoundException` | В настройках модуля нет ключа `userField` или ключа `access` в нем, модуль не подключается или класс из настроек не наследует `UserFieldAccess` |

## Особенности

Настройки метод читает через `Configuration::getInstance` и берет ключ `userField`. Имя класса лежит в ключе `access`.

Класс проверяется через `is_a` с третьим аргументом `true`, поэтому подходит наследник любого уровня.

Модуль метод подключает сам через `Loader::includeModule`, отдельный вызов загрузчика перед ним не нужен.

## Примеры

**Пример.** Код создает объект доступа для модуля `catalog` и выводит класс объекта. Второй вызов показывает отказ для модуля без настроек:

```php
<?php
use Bitrix\Main\UserField\UserFieldAccess;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$access = UserFieldAccess::getInstance('catalog', 1);
echo get_class($access) . PHP_EOL;

try
{
    UserFieldAccess::getInstance('main', 1);
}
catch (\Bitrix\Main\ObjectNotFoundException $e)
{
    echo $e->getMessage();
}
```

Например:

```text
Bitrix\Catalog\UserField\UserFieldAccess
No settings for UserFieldAccess
```

## Смотрите также

- [getUserId](get-user-id.md)
- [setUserId](set-user-id.md)
