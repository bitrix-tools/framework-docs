---
title: Проверить запись при импорте onBeforeItemImportAdd
description: Событие onBeforeItemImportAdd модуля highloadblock вызывается при импорте Highload-блока из XML перед сохранением каждой записи. Параметры, изменение данных, отмена импорта.
---

{% note info "" %}

**Модуль:** `highloadblock`

**Вызывает:** импорт Highload-блока из XML в административном разделе

**Подписка:** `EventManager::addEventHandler`

{% endnote %}

Событие `onBeforeItemImportAdd` вызывается для каждой записи из XML-файла до ее сохранения. В обработчике изменяют значения полей или останавливают импорт с ошибкой. Событие срабатывает и для новых записей, и для тех, которые уже есть в блоке и которые импорт обновит.

Сигнатура обработчика:

```php
function (\Bitrix\Main\Event $event): ?\Bitrix\Main\ORM\EventResult
```

## Параметры обработчика

Обработчик получает объект [Bitrix\Main\Event](../../main/event/index.md). Значения читают методом [getParameter](../../main/event/get-parameter.md).

#|
|| **Ключ** | **Описание** ||
|| ITEM<br>`array` | Содержит запись из XML вида `код поля => значение`. Ключ `ID` содержит идентификатор записи из файла или строку `unknown`, если его нет ||
|| USER_FIELDS<br>`array` | Содержит описания пользовательских полей блока, ключ массива — код поля ||
|| NS<br>`array` | Содержит состояние импорта. Ключ `object` — `ID` блока, `count` — номер текущей записи, `xml_id` — код поля, по которому импорт ищет существующую запись ||
|#

Значения в `ITEM` еще не преобразованы и приходят строками. Массив множественного поля приходит строкой с префиксом `serialize#`, файл — путем из XML, вариант списка — текстом.

## Возвращаемое значение

Верните объект [Bitrix\Main\ORM\EventResult](../../main/orm/event-result/index.md):

- чтобы изменить запись, передайте в метод [modifyFields](../../main/orm/event-result/modify-fields.md) массив `['ITEM' => $item]`, где `$item` — запись со всеми полями,
- чтобы остановить импорт, добавьте ошибку методом [addError](../../main/orm/event-result/add-error.md).

Если менять ничего не нужно, обработчик может ничего не возвращать.

{% note warning "" %}

Не возвращайте `Bitrix\Main\EventResult`. У этого класса нет методов, которые вызывает импорт, и импорт завершится ошибкой PHP.

{% endnote %}

## Особенности

- Ошибка останавливает весь импорт, а не пропускает одну запись. Записи, сохраненные до ошибки, остаются в блоке.
- Массив в ключе `ITEM` заменяет данные из XML целиком. Поля, которых в нем нет, импорт не запишет. У обновляемой записи они сохранят прежние значения.
- Добавляйте в `ITEM` только поля, которые есть в блоке. Неизвестный код поля остановит импорт с ошибкой.

## Пример

Разместите код в файле `/local/php_interface/init.php`.

**Пример.** Код приводит значение `UF_CODE` к нижнему регистру и останавливает импорт, если код пустой:

```php
<?php
use Bitrix\Main\Event;
use Bitrix\Main\EventManager;
use Bitrix\Main\ORM\EntityError;
use Bitrix\Main\ORM\EventResult;

EventManager::getInstance()->addEventHandler(
    'highloadblock',
    'onBeforeItemImportAdd',
    static function (Event $event): ?EventResult
    {
        $item = $event->getParameter('ITEM');

        if (!array_key_exists('UF_CODE', $item))
        {
            return null;
        }

        $result = new EventResult();
        $code = mb_strtolower(trim((string)$item['UF_CODE']));

        if ($code === '')
        {
            $result->addError(new EntityError('Не заполнен код записи'));

            return $result;
        }

        $item['UF_CODE'] = $code;
        $result->modifyFields(['ITEM' => $item]);

        return $result;
    }
);
```

Обработчик сработает для любого Highload-блока, в котором есть поле `UF_CODE`. Чтобы ограничить его одним блоком, сравните `ID` блока из `$event->getParameter('NS')['object']`.

## Смотрите также

- [Создание, настройка и перенос Highload-блоков](../../../modules/highloadblocks/manage-highloadblocks.md)
- [EventManager::addEventHandler](../../main/event-manager/add-event-handler.md)
