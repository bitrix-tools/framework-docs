---
title: Получить текст последней ошибки CIBlockProperty::getLastError
description: 'Метод CIBlockProperty::getLastError возвращает текст последней ошибки Add или Update этого объекта. Формат сообщений и когда метод пуст.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockProperty::getLastError` возвращает текст последней ошибки методов [Add](add.md) и [Update](update.md) этого объекта.

Сигнатура метода в классе `CIBlockProperty`:

```php
public function getLastError(): string
```

## Возвращаемое значение {#value}

Метод возвращает строку с текстом ошибки. Если ошибки не было, возвращается пустая строка.

Несколько сообщений метод разделяет тегом `<br>`, поэтому строку читают как HTML или делят по этому тегу.

## Особенности

-  Перед каждой проверкой полей метод сбрасывает текст ошибки. Результат относится только к последнему вызову `Add` или `Update` этого объекта.

-  В текст попадают ошибки проверки полей и ошибки записи в базу данных. Сообщения проверки полей собираются из всех найденных причин сразу.

-  Метод `Delete` текст ошибки сюда не записывает. Причину отмены удаления читают через исключение приложения.

-  Текст ошибки хранится в открытом свойстве `LAST_ERROR` объекта. Метод возвращает это же значение.

## Примеры

Пример создает инфоблок и свойство с кодом, который не проходит проверку, затем выводит результат и текст ошибки.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblockId = 0;

try
{
    $iblock = new CIBlock();
    $iblockId = $iblock->Add([
        'NAME' => 'Демонстрационный инфоблок',
        'CODE' => 'demo_property_error',
        'IBLOCK_TYPE_ID' => 'news',
        'SITE_ID' => 's1',
        'WORKFLOW' => 'N',
    ]);

    if (!$iblockId)
    {
        throw new RuntimeException($iblock->getLastError());
    }

    $property = new CIBlockProperty();
    $propertyId = $property->Add([
        'IBLOCK_ID' => $iblockId,
        'NAME' => 'Код с ошибкой',
        'CODE' => '1BAD-CODE',
        'PROPERTY_TYPE' => 'S',
    ]);

    echo 'Результат: ', var_export($propertyId, true), PHP_EOL;
    echo 'Ошибка: ', $property->getLastError(), PHP_EOL;
}
finally
{
    if ($iblockId)
    {
        CIBlock::Delete($iblockId);
    }
}
```

Код выведет:

```text
Результат: false
Ошибка: Код свойства не может начинаться с цифры.: 1BAD-CODE<br>Код свойства может состоять только из латинских символов, цифр и знака подчеркивания.: 1BAD-CODE<br>
```

## Смотрите также

- [Добавить свойство](add.md)
- [Изменить свойство](update.md)
