---
title: Удалить региональные настройки CultureTable::delete
description: Метод CultureTable::delete удаляет региональные настройки так же, как DataManager::delete, но сначала проверяет, что на них не ссылается ни один язык и ни один сайт.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CultureTable::delete` удаляет региональные настройки по идентификатору. Он переопределяет метод [DataManager::delete](../../orm/data/data-manager/delete.md). Сначала метод ищет языки и сайты, у которых поле `CULTURE_ID` равно переданному идентификатору. Если такие языки или сайты нашлись, метод возвращает ошибки и не удаляет запись. Если их нет, метод вызывает родительский метод, который отправляет события ORM и удаляет запись.

Сигнатура метода в классе `Bitrix\Main\Localization\CultureTable`:

```php
public static function delete($id)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `int` | Задает идентификатор региональных настроек — значение поля `ID` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\ORM\Data\DeleteResult`. Метод `isSuccess` этого объекта возвращает `false` в двух случаях:

- на региональные настройки ссылается язык или сайт,
- обработчик события `OnBeforeDelete` вернул ошибку.

Метод добавляет в результат отдельную ошибку `Bitrix\Main\ORM\EntityError` с кодом `BX_ERROR` для каждого языка и каждого сайта. Текст ошибки содержит идентификатор языка или сайта, например «Невозможно удалить региональные настройки (используются в языке ru).».

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Код передал идентификатор `null` или массив с неизвестным полем, а языки и сайты не ссылаются на значение из массива |
| `Bitrix\Main\DB\SqlQueryException` | База данных отклонила запрос |

## Особенности

- Метод проверяет все языки и сайты, в том числе неактивные.
- Метод проверяет только языки и сайты. Если на региональные настройки ссылаются записи другого модуля, этот модуль должен запретить удалять их в обработчике события ORM `CultureOnBeforeDelete`. Так советует комментарий в коде метода.
- Если на региональные настройки ссылается язык или сайт, метод не отправляет события ORM. Обработчики `OnBeforeDelete` срабатывают, только если проверка языков и сайтов прошла.
- Метод не проверяет, есть ли запись. Для несуществующего идентификатора метод `isSuccess` возвращает `true`, как и в родительском методе.

## Примеры

**Пример.** Код создает временные региональные настройки `demo_api_culture` и добавляет обработчик события `CultureOnBeforeDelete`, который запрещает их удалять. Первый вызов `delete` возвращает ошибку обработчика. Затем код убирает обработчик и удаляет запись. Блок `finally` убирает обработчик и удаляет временные региональные настройки, если пример прервался:

```php
<?php
use Bitrix\Main\Event;
use Bitrix\Main\EventManager;
use Bitrix\Main\Localization\CultureTable;
use Bitrix\Main\ORM\EntityError;
use Bitrix\Main\ORM\EventResult;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$id = CultureTable::add([
    'CODE' => 'demo_api_culture',
    'NAME' => 'demo_api_culture',
])->getId();

$eventManager = EventManager::getInstance();
$handlerKey = $eventManager->addEventHandler(
    'main',
    'CultureOnBeforeDelete',
    function (Event $event) use ($id)
    {
        $result = new EventResult();
        if ((int)$event->getParameter('id')['ID'] === $id)
        {
            $result->addError(new EntityError('The culture is used by the demo module'));
        }

        return $result;
    }
);

try
{
    $result = CultureTable::delete($id);
    echo var_export($result->isSuccess(), true) . ' ' . implode('; ', $result->getErrorMessages()) . "\n";

    $eventManager->removeEventHandler('main', 'CultureOnBeforeDelete', $handlerKey);
    $handlerKey = null;

    $result = CultureTable::delete($id);
    echo var_export($result->isSuccess(), true) . ' ' . CultureTable::getCount(['=ID' => $id]) . "\n";
}
finally
{
    if ($handlerKey !== null)
    {
        $eventManager->removeEventHandler('main', 'CultureOnBeforeDelete', $handlerKey);
    }
    CultureTable::delete($id);
}
```

Код выведет:

```text
false The culture is used by the demo module
true 0
```

Обработчик получает первичный ключ в параметре `id` массивом `['ID' => <идентификатор>]`.

## Смотрите также

- [CultureTable::update](update.md)
- [DataManager::delete](../../orm/data/data-manager/delete.md)
- [EventResult::addError](../../orm/event-result/add-error.md)
- [EventManager::addEventHandler](../../event-manager/add-event-handler.md)
- [Прервать операцию ошибкой](../../../../orm/entity-operations.md#add-error)
