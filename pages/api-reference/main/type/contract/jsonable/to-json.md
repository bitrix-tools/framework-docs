---
title: Получить данные объекта строкой JSON Jsonable::toJson
description: Метод Jsonable::toJson кодирует данные объекта в строку JSON с заданными флагами json_encode.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Jsonable::toJson` возвращает данные объекта строкой JSON. Класс, который реализует интерфейс, сам решает, какие данные попадут в строку.

Сигнатура метода в интерфейсе `Bitrix\Main\Type\Contract\Jsonable`:

```php
public function toJson($options = 0);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| options | `int` | Задает флаги `json_encode`, например `JSON_UNESCAPED_UNICODE`. По умолчанию — `0` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Интерфейс не фиксирует тип результата. Сигнатура тип не объявляет, докблок указывает `array`, а название метода рассчитано на строку JSON. Реализации в модулях возвращают строку или массив. Например, `Bitrix\Disk\Document\Models\DocumentSessionContext` возвращает строку, а `Bitrix\Socialnetwork\Item\Workgroup` — массив.

## Особенности

Метод [Json::setData](../../../engine/response/json/set-data.md) вызывает `toJson` с флагами из конструктора ответа и кодирует результат еще раз. Строка из `toJson` попадает в ответ строкой JSON, например `"{\"code\":\"kg\"}"`, а массив — объектом. Объект `Jsonable` внутри массива данных метод обрабатывает так же.

Ответ [AjaxJson](../../../engine/response/ajax-json/index.md) передает флаги `0`, и строка из `toJson` попадает в поле `data` строкой. Модуль `rest` метод `toJson` не вызывает.

Если объект реализует и `JsonSerializable`, и `Jsonable`, `Json::setData` вызовет только `jsonSerialize`. Если объект реализует и `Jsonable`, и [Arrayable](../arrayable/index.md), `Json::setData` вызовет только `toJson`.

## Примеры

**Пример.** Класс единицы измерения кодирует код и название. Код вызывает `toJson` без флагов и с флагом `JSON_UNESCAPED_UNICODE`:

```php
<?php
use Bitrix\Main\Type\Contract\Jsonable;
use Bitrix\Main\Web\Json;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnit implements Jsonable
{
    private string $code;
    private string $title;

    public function __construct(string $code, string $title)
    {
        $this->code = $code;
        $this->title = $title;
    }

    public function toJson($options = 0)
    {
        return Json::encode(['code' => $this->code, 'title' => $this->title], $options);
    }
}

$unit = new DemoUnit('kg', 'Килограмм');

echo $unit->toJson() . PHP_EOL;
echo $unit->toJson(JSON_UNESCAPED_UNICODE);
```

Код выведет:

```text
{"code":"kg","title":"\u041a\u0438\u043b\u043e\u0433\u0440\u0430\u043c\u043c"}
{"code":"kg","title":"Килограмм"}
```

Первая строка — вызов без флагов, `toJson` записывает кириллицу кодами `\uXXXX`. Во второй строке флаг `JSON_UNESCAPED_UNICODE` оставил кириллицу как есть.

## Смотрите также

- [Jsonable](index.md)
- [Arrayable::toArray](../arrayable/to-array.md)
- [Web\Json::encode](../../../web/json/encode.md)
