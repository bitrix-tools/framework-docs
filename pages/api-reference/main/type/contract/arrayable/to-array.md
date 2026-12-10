---
title: Получить данные объекта массивом Arrayable::toArray
description: Метод Arrayable::toArray возвращает данные объекта массивом. Ответ JSON ядра вызывает метод, когда кодирует объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Arrayable::toArray` возвращает данные объекта массивом. Класс, который реализует интерфейс, сам решает, какие ключи и значения попадут в массив.

Сигнатура метода в интерфейсе `Bitrix\Main\Type\Contract\Arrayable`:

```php
public function toArray();
```

## Возвращаемое значение

Метод возвращает массив. Тип указан только в докблоке интерфейса: сигнатура его не объявляет, поэтому реализация может указать `: array` сама.

## Особенности

Метод [Json::setData](../../../engine/response/json/set-data.md) вызывает `toArray` и обходит полученный массив. `Json::setData` преобразует значения массива так же, как остальные данные ответа. Вложенный объект `Arrayable` тоже превращается в массив, а объект `Bitrix\Main\Type\DateTime` — в строку даты. В свойства обычных объектов метод не заходит.

Если объект реализует и `JsonSerializable`, и `Arrayable`, `Json::setData` вызовет только `jsonSerialize`. Если объект реализует и [Jsonable](../jsonable/index.md), и `Arrayable`, метод вызовет только `toJson`. Модуль `rest` сначала вызывает `toArray`, поэтому в REST-ответе тот же объект может выглядеть иначе. Чтобы структура ответов совпадала, верните из `jsonSerialize` результат `toArray`.

## Примеры

**Пример 1.** Класс единицы измерения реализует `toArray`. Код передает объект в ответ `Json` и выводит тело ответа:

```php
<?php
use Bitrix\Main\Engine\Response\Json;
use Bitrix\Main\Type\Contract\Arrayable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnit implements Arrayable
{
    private string $code;
    private string $title;

    public function __construct(string $code, string $title)
    {
        $this->code = $code;
        $this->title = $title;
    }

    public function toArray(): array
    {
        return [
            'code' => $this->code,
            'title' => $this->title,
        ];
    }
}

$response = new Json(new DemoUnit('kg', 'Kilogram'));

echo $response->getContent();
```

Код выведет `{"code":"kg","title":"Kilogram"}`.

**Пример 2.** Класс реализует и `Arrayable`, и `JsonSerializable`, и методы возвращают разные данные. Ответ `Json` берет данные из `jsonSerialize`:

```php
<?php
use Bitrix\Main\Engine\Response\Json;
use Bitrix\Main\Type\Contract\Arrayable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoShortUnit implements Arrayable, JsonSerializable
{
    public function toArray(): array
    {
        return [
            'code' => 'kg',
            'title' => 'Kilogram',
        ];
    }

    public function jsonSerialize(): array
    {
        return [
            'code' => 'kg',
        ];
    }
}

$response = new Json(new DemoShortUnit());

echo $response->getContent();
```

Код выведет `{"code":"kg"}`: ключа `title` в ответе нет.

## Смотрите также

- [Arrayable](index.md)
- [Json::setData](../../../engine/response/json/set-data.md)
- [Page::toArray](../../../engine/response/data-type/page/to-array.md)
