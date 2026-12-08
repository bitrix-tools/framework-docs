---
title: Задать контекст авторизации EntityObject::defineAuthContext
description: Метод EntityObject::defineAuthContext сохраняет в объекте ORM контекст авторизации. ORM передает идентификатор пользователя из контекста, когда проверяет и сохраняет пользовательские поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::defineAuthContext` сохраняет в объекте контекст авторизации `Bitrix\Main\Authentication\Context`. Когда [save](save.md) добавляет или изменяет запись, методы `DataManager::add` и `update` берут из контекста идентификатор пользователя и передают его, когда проверяют и сохраняют пользовательские поля `UF_*`.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
final public function defineAuthContext(Context $authContext)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| authContext\* | `Bitrix\Main\Authentication\Context` | Задает контекст авторизации. Метод `getUserId` контекста возвращает идентификатор пользователя, от имени которого ORM сохраняет пользовательские поля |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Контекст доступен через свойство `authContext` объекта. Запись `$object->authContext = $context` вызывает этот метод.
- Методы [DataManager::add](../../data/data-manager/add.md) и [DataManager::update](../../data/data-manager/update.md) задают контекст сами, если передать данные в расширенном формате `['fields' => [...], 'auth_context' => $context]`. В плоском массиве полей ключ `auth_context` не действует.
- Если контекста нет или идентификатор пользователя в нем равен `0`, проверка пользовательских полей получает `false` вместо идентификатора.

## Примеры

**Пример.** Код задает объекту контекст авторизации пользователя с идентификатором `1` и читает его из свойства. Запроса к базе данных нет, поэтому таблица не нужна:

```php
<?php
use Bitrix\Main\Authentication\Context;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_measure_units';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            (new StringField('CODE'))->configureRequired(),
            (new StringField('NAME'))->configureNullable(),
        ];
    }
}

$unit = DemoUnitTable::createObject();
$unit->defineAuthContext((new Context())->setUserId(1));

echo $unit->authContext->getUserId();
```

Код выведет `1`.

## Смотрите также

- [EntityObject::save](save.md)
- [DataManager::add](../../data/data-manager/add.md)
