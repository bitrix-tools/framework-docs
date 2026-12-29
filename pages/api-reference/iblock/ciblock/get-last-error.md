---
title: Получить текст последней ошибки CIBlock::getLastError
description: 'Метод CIBlock::getLastError возвращает текст последней ошибки Add или Update этого объекта. Разделитель сообщений и очистка текста перед выводом.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlock::getLastError` возвращает текст последней ошибки, которую записал метод [Add](add.md) или [Update](update.md) этого объекта. Метод читают у того же объекта класса, который выполнял запись.

Сигнатура метода в классе `CIBlock`:

```php
public function getLastError(): string
```

## Возвращаемое значение

Метод возвращает строку. Если ошибки не было, строка пустая.

## Особенности

-  Строка хранится в свойстве объекта `LAST_ERROR`. Каждый вызов `Add` или `Update` начинает проверку с очистки этого свойства.

-  Несколько сообщений разделены тегом `<br>`. Перед выводом вне HTML уберите теги функцией `strip_tags`, иначе они попадут в текст.

-  Метод [Delete](delete.md) и метод [SetPermission](set-permission.md) строку последней ошибки не заполняют. Причину отказа удаления читают через `$APPLICATION->GetException()`.

-  Массив полей `Add` и `Update` принимают по значению, поэтому ключ `RESULT_MESSAGE` вызывающий код не увидит. Этот ключ получают только обработчики событий `OnAfterIBlockAdd` и `OnAfterIBlockUpdate`.

## Примеры

Пример вызывает ошибку проверки полей и выводит очищенный текст сообщения.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblock = new CIBlock();

$result = $iblock->Add([
    'NAME' => '',
    'IBLOCK_TYPE_ID' => 'news',
    'SITE_ID' => 's1',
    'WORKFLOW' => 'N',
]);

var_export($result);
echo PHP_EOL;
echo strip_tags($iblock->getLastError()), PHP_EOL;
```

Код выведет:

```text
false
Не введено название информационного блока.
```

## Смотрите также

- [Добавить инфоблок](add.md)
- [Изменить инфоблок](update.md)
- [Удалить инфоблок](delete.md)
