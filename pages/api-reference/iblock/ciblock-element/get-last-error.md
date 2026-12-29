---
title: Получить текст последней ошибки CIBlockElement::getLastError
description: 'Метод CIBlockElement::getLastError возвращает текст последней ошибки Add или Update этого объекта. Сообщения разделены тегом br, статические методы ошибку не записывают.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockElement::getLastError` возвращает текст ошибки, которую записал последний вызов `Add` или `Update` этого же объекта.

Сигнатура метода в классе `CIBlockElement`:

```php
public function getLastError(): string
```

## Возвращаемое значение

Метод возвращает строку. Если ошибки не было, строка пустая.

Несколько сообщений метод разделяет тегом `<br>`. Для вывода в консоль или в текст без разметки примените к результату `strip_tags`.

## Особенности

-  Текст ошибки хранится в объекте. Метод возвращает сообщение последнего вызова `Add` или `Update` этого объекта, а не последней операции вообще.

-  Статические методы класса ошибку в объект не записывают. Для `Delete` причину отказа читают через `$APPLICATION->GetException()`.

-  Для несуществующего элемента `Update` возвращает `false` и не меняет сохраненный текст. В результате может остаться сообщение от прошлого вызова того же объекта.

## Примеры

Пример создает временный инфоблок и пробует добавить элемент без названия. Название обязательно, поэтому `Add` возвращает `false`, а `getLastError` — текст ошибки.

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
        'IBLOCK_TYPE_ID' => 'news',
        'SITE_ID' => 's1',
        'CODE' => 'demo_error',
        'NAME' => 'Демонстрационный инфоблок',
        'WORKFLOW' => 'N',
    ]);

    if (!$iblockId)
    {
        throw new RuntimeException($iblock->getLastError());
    }

    $element = new CIBlockElement();
    $elementId = $element->Add([
        'IBLOCK_ID' => $iblockId,
    ]);

    echo 'Результат: ', var_export($elementId, true), PHP_EOL;
    echo 'Ошибка: ', strip_tags($element->getLastError()), PHP_EOL;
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
Ошибка: Не введено название.
```

## Смотрите также

- [Добавить элемент](add.md)
- [Изменить элемент](update.md)
