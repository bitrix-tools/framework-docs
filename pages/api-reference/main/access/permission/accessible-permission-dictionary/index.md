---
title: AccessiblePermissionDictionary — интерфейс словаря прав
description: Интерфейс Bitrix\Main\Access\Permission\AccessiblePermissionDictionary задает контракт словаря прав модуля. Словарь отдает тип, название, список прав и путь предков права.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Access\Permission`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс описывает словарь прав модуля: справочник прав, из которого подсистема доступа берет тип права, название, полный список и путь предков. Модуль объявляет права константами в своем классе, а интерфейс задает методы, которыми этот класс отвечает на запросы подсистемы.

Готовая основа словаря — абстрактный класс [PermissionDictionary](../permission-dictionary/index.md). Он реализует интерфейс, собирает список прав рефлексией по константам класса и берет названия из языковых фраз. Свой словарь пишут наследником этого класса, а интерфейс реализуют напрямую, только если нужна другая механика хранения прав.

## Методы интерфейса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getType](get-type.md) | Возвращает тип права | |
| [getTitle](get-title.md) | Возвращает название права | |
| [getList](get-list.md) | Возвращает список прав словаря | |
| [getParentsPath](get-parents-path.md) | Возвращает путь предков права | |

## Реализации

| Класс | Описание |
| --- | --- |
| [PermissionDictionary](../permission-dictionary/index.md) | Абстрактная основа словаря: собирает права из констант класса и берет названия из языковых фраз |

## Примеры

**Пример.** Код объявляет словарь `DemoPermissionDictionary`, который реализует интерфейс напрямую, без базового класса. Словарь хранит два права и отвечает на все запросы интерфейса. Затем код проверяет, что объект класса реализует интерфейс, и запрашивает тип, название и путь предков права:

```php
<?php
use Bitrix\Main\Access\Permission\AccessiblePermissionDictionary;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoPermissionDictionary implements AccessiblePermissionDictionary
{
    public const VIEW = 1;
    public const EDIT = 2;

    public static function getType($permissionId): string
    {
        return 'toggler';
    }

    public static function getTitle($permissionId): string
    {
        return $permissionId === self::VIEW ? 'Просмотр' : 'Изменение';
    }

    public static function getList(): array
    {
        return [
            self::VIEW => ['NAME' => 'VIEW', 'LEVEL' => 0],
            self::EDIT => ['NAME' => 'EDIT', 'LEVEL' => 0],
        ];
    }

    public static function getParentsPath(string $permissionId): ?string
    {
        return null;
    }
}

$dictionary = DemoPermissionDictionary::class;

var_export(is_a($dictionary, AccessiblePermissionDictionary::class, true));
echo PHP_EOL;
echo $dictionary::getType(DemoPermissionDictionary::VIEW), ' ';
echo $dictionary::getTitle(DemoPermissionDictionary::EDIT), ' ';
echo var_export($dictionary::getParentsPath('1.2'), true), PHP_EOL;
```

Код выведет:

```text
true
toggler Изменение NULL
```

## Смотрите также

- [PermissionDictionary](../permission-dictionary/index.md)
- [PermissionDictionary::getType](../permission-dictionary/get-type.md)
- [PermissionDictionary::getList](../permission-dictionary/get-list.md)
