---
title: Проверить поля права роли AccessPermissionTable::checkFields
description: Метод AccessPermissionTable::checkFields проверяет поля записи права роли перед добавлением и изменением. Для новой записи метод требует непустые ROLE_ID, PERMISSION_ID и VALUE и не дает разрешить право при запрещенном родителе.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessPermissionTable::checkFields` проверяет поля записи права роли перед добавлением и изменением. Сначала метод вызывает родительский метод [DataManager::checkFields](../../../orm/data/data-manager/check-fields.md) с проверками ORM, затем проверяет право родителя. Методы [add](../../../orm/data/data-manager/add.md) и [update](../../../orm/data/data-manager/update.md) вызывают его сами.

Сигнатура метода в классе `Bitrix\Main\Access\Permission\AccessPermissionTable`:

```php
public static function checkFields(Result $result, $primary, array $data)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| result\* | `Bitrix\Main\ORM\Data\Result` | Задает объект, в который метод запишет ошибки |
| primary\* | `mixed` | Задает первичный ключ изменяемой записи. Для новой записи — `null` |
| data\* | `array` | Задает значения полей `имя поля => значение` |

Сигнатура PHP объявляет типы `result` и `data`.

## Возвращаемое значение

Метод ничего не возвращает. Метод `getErrors` объекта `result` возвращает ошибки.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | В `data` есть поле, которого нет в таблице. Исключение выбрасывает родительский метод |

## Особенности

- Если проверки ORM нашли ошибку, метод не выполняет свои проверки.
- Метод считает поля `ROLE_ID`, `PERMISSION_ID` и `VALUE` заполненными, только если их значения приводятся к `true`. Значение `0` метод считает пустым, хотя проверка ORM его пропускает.
- Для новой записи, у которой `primary` пустой, метод записывает ошибку, если поле не заполнено. Поэтому метод `add` не добавит запись со значением `VALUE = 0`.
- При изменении записи, если поле не заполнено, метод дополняет `data` недостающими полями из текущей записи. Дополненный массив нужен только для проверки, в таблицу метод его не пишет. Метод не заменяет значение `0`, переданное в `data`.
- Если `VALUE` не равно `0`, метод ищет у той же роли непосредственно родительское право со значением `0`. Если оно есть, метод записывает ошибку. Права выше непосредственного родителя метод не проверяет.
- Текст ошибки берется из языковой фразы `ACCESS_PERMISSION_PARENT_VALIDATE_ERROR`, на русском — «При сохранении настроек произошла ошибка.». Ошибка не указывает поле.

## Примеры

**Пример.** Код проверяет поля двух новых записей права `1` со значениями `VALUE_YES` и `VALUE_NO`. Запись с запретом не проходит проверку. У права `1` нет родителя, поэтому метод не обращается к таблице и рабочая таблица в базе данных не нужна:

```php
<?php
use Bitrix\Main\Access\Permission\AccessPermissionTable;
use Bitrix\Main\Access\Permission\PermissionDictionary;
use Bitrix\Main\ORM\Data\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoPermissionTable extends AccessPermissionTable
{
    public static function getTableName()
    {
        return 'demo_api_access_permission';
    }
}

foreach ([PermissionDictionary::VALUE_YES, PermissionDictionary::VALUE_NO] as $value)
{
    $result = new Result();
    DemoPermissionTable::checkFields($result, null, [
        'ROLE_ID' => 1,
        'PERMISSION_ID' => '1',
        'VALUE' => $value,
    ]);

    echo $value . ' ' . ($result->isSuccess() ? 'ok' : implode(', ', $result->getErrorMessages())) . "\n";
}
```

На установке с русским языком интерфейса код выведет:

```text
1 ok
0 При сохранении настроек произошла ошибка.
```

## Смотрите также

- [AccessPermissionTable](index.md)
- [DataManager::checkFields](../../../orm/data/data-manager/check-fields.md)
