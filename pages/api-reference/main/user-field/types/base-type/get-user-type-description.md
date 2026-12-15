---
title: Получить описание типа BaseType::getUserTypeDescription
description: Метод BaseType::getUserTypeDescription возвращает массив с описанием типа пользовательского поля. Укажите метод обработчиком события OnUserTypeBuildList, чтобы зарегистрировать свой тип.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseType::getUserTypeDescription` возвращает описание типа — код, класс, название и функции вывода. Менеджер полей хранит это описание и по нему находит класс типа.

Укажите метод обработчиком события `OnUserTypeBuildList` модуля `main`, чтобы зарегистрировать тип. Событие не передает обработчику аргументы.

Сигнатура метода в классе `Bitrix\Main\UserField\Types\BaseType`:

```php
public static function getUserTypeDescription(): array
```

## Параметры

Нет параметров.

## Возвращаемое значение

Метод возвращает массив. Класс `BaseType` заполняет первые пять ключей, а защищенный метод `getDescription` наследника — остальные.

| Ключ | Тип | Описание |
| --- | --- | --- |
| `USER_TYPE_ID` | `string` | Код типа из константы `USER_TYPE_ID` |
| `CLASS_NAME` | `string` | Имя класса, у которого вызвали метод |
| `VIEW_CALLBACK` | `array` | Функция просмотра в публичной части — метод [renderView](render-view.md) |
| `EDIT_CALLBACK` | `array` | Функция редактирования в публичной части — метод [renderEdit](render-edit.md) |
| `USE_FIELD_COMPONENT` | `bool` | Всегда `true`. Сообщает менеджеру, что компонент сам экранирует значения и выводит все значения множественного поля в административной форме |
| `DESCRIPTION` | `string` | Название типа, если его вернул `getDescription` |
| `BASE_TYPE` | `string` | Базовый тип, если его вернул `getDescription` |

## Особенности

- Ключи из `getDescription` перекрывают ключи `BaseType`. Так наследник может указать другую функцию в `VIEW_CALLBACK` или `EDIT_CALLBACK`.
- Менеджер хранит типы по ключу `USER_TYPE_ID`. Если два обработчика вернули один код, действует описание от последнего обработчика. Так можно заменить класс системного типа.
- Менеджер вызывает событие один раз и запоминает список типов. Добавляйте обработчик до первого обращения к полям.

## Примеры

**Пример.** Код регистрирует тип `demo_unit` на время скрипта и читает его описание через менеджер полей:

```php
<?php
use Bitrix\Main\EventManager;
use Bitrix\Main\UserField\Types\StringType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitType extends StringType
{
    public const USER_TYPE_ID = 'demo_unit';

    public static function getDescription(): array
    {
        return [
            'DESCRIPTION' => 'Единица измерения',
            'BASE_TYPE' => CUserTypeManager::BASE_TYPE_STRING,
        ];
    }
}

EventManager::getInstance()->addEventHandler(
    'main',
    'OnUserTypeBuildList',
    [DemoUnitType::class, 'getUserTypeDescription']
);

global $USER_FIELD_MANAGER;

$type = $USER_FIELD_MANAGER->GetUserType('demo_unit');

echo $type['DESCRIPTION'] . PHP_EOL;
echo $type['CLASS_NAME'] . PHP_EOL;
echo implode('::', $type['VIEW_CALLBACK']);
```

Код выведет:

```text
Единица измерения
DemoUnitType
DemoUnitType::renderView
```

## Смотрите также

- [Как создать свой тип](index.md#custom-type)
- [EventManager::addEventHandler](../../../event-manager/add-event-handler.md)
- [Зарегистрировать тип поля](../../../../../cms-basics/userfields-main-types.md#register-type)
