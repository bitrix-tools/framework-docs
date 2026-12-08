---
title: Page — страница списка в ответе контроллера
description: Класс Bitrix\Main\Engine\Response\DataType\Page хранит записи одной страницы списка под ключом-идентификатором и общее число записей. Действие контроллера возвращает его вместо массива.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\Response\DataType`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Page` описывает одну страницу списка, который возвращает действие контроллера. Объект хранит три значения:

- идентификатор — ключ, под которым записи попадут в ответ, например `units`,
- записи текущей страницы,
- общее число записей или замыкание, которое его считает.

В AJAX-ответе объект превращается в массив `{"units": [...]}`. Общее число записей в такой ответ не попадает.

Общее число записей использует модуль `rest`. Модуль добавляет в корень ответа REST-метода, рядом с `result`, ключ `total` и ключ `next`, если есть следующая страница. Модуль считает смещение по параметру запроса `start` при странице в 50 записей.

Замыкание вместо числа откладывает подсчет записей. Модуль `rest` не вызывает [getTotalCount](get-total-count.md), если REST-метод вызвали с параметром `start`, равным `-1`. Тогда модуль не считает записи.

С записями объекта можно работать как с массивом — перебирать в `foreach`, читать, добавлять и удалять элементы по ключу.

Подробнее о контроллерах — в статье [Контроллеры](../../../../../../framework/controllers.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает страницу списка | |
| [getId](get-id.md) | Возвращает идентификатор списка | |
| [getItems](get-items.md) | Возвращает массив записей страницы | |
| [getTotalCount](get-total-count.md) | Возвращает общее число записей | |
| [toArray](to-array.md) | Возвращает записи под ключом-идентификатором | |
| [jsonSerialize](json-serialize.md) | Возвращает данные для `json_encode` | |
| [getIterator](get-iterator.md) | Возвращает итератор для перебора записей | |
| [offsetExists](offset-exists.md) | Проверяет, есть ли запись с ключом | |
| [offsetGet](offset-get.md) | Возвращает запись по ключу | |
| [offsetSet](offset-set.md) | Задает или добавляет запись | |
| [offsetUnset](offset-unset.md) | Удаляет запись по ключу | |

## Наследование

Класс объявлен `final`, наследовать его нельзя. Класс реализует интерфейсы:

- `Bitrix\Main\Type\Contract\Arrayable` — метод [toArray](to-array.md),
- `IteratorAggregate` — метод [getIterator](get-iterator.md),
- `ArrayAccess` — методы `offsetExists`, `offsetGet`, `offsetSet` и `offsetUnset`,
- `JsonSerializable` — метод [jsonSerialize](json-serialize.md).

## Примеры

**Пример.** Действие контроллера возвращает вторую страницу списка единиц измерения по две записи. Замыкание считает общее число записей. Код запускает действие из консоли без префильтров и оборачивает результат в [AjaxJson](../../ajax-json/index.md) так же, как это делает ядро:

```php
<?php
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\Engine\Response\AjaxJson;
use Bitrix\Main\Engine\Response\DataType\Page;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitController extends Controller
{
    private const UNITS = ['kg', 'g', 't', 'lb', 'oz'];

    public function configureActions()
    {
        return ['list' => ['prefilters' => []]];
    }

    public function listAction(int $page = 1): Page
    {
        $items = array_slice(self::UNITS, ($page - 1) * 2, 2);

        return new Page('units', $items, static function ()
        {
            return count(self::UNITS);
        });
    }
}

$controller = new DemoUnitController();
$page = $controller->run('list', [['page' => 2]]);

echo (new AjaxJson($page))->getContent() . ' ' . $page->getTotalCount();
```

Код выведет `{"status":"success","data":{"units":["t","lb"]},"errors":[]} 5`.

## Смотрите также

- [AjaxJson](../../ajax-json/index.md)
- [Json](../../json/index.md)
- [PageNavigation](../../../../ui/page-navigation/index.md)
- [Controller](../../../controller/index.md)
