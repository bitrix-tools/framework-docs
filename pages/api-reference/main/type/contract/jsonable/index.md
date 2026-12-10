---
title: Jsonable — объект, который отдает свои данные строкой JSON
description: Интерфейс Bitrix\Main\Type\Contract\Jsonable описывает объект, который сам кодирует свои данные в строку JSON методом toJson.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Type\Contract`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `Jsonable` реализуют классы, объекты которых сами кодируют свои данные в строку JSON. Метод [toJson](to-json.md) принимает флаги `json_encode` вызывающего кода и возвращает готовую строку.

Ответы [Json](../../../engine/response/json/index.md) и [AjaxJson](../../../engine/response/ajax-json/index.md) вызывают `toJson`, когда кодируют данные, и кодируют результат еще раз. Если `toJson` вернул строку, клиент получит строку JSON, а не объект. Модуль `rest` интерфейс не проверяет. Чтобы объект попал в AJAX-ответ или REST-ответ объектом, реализуйте [Arrayable](../arrayable/index.md) или `JsonSerializable`.

## Методы интерфейса

| Метод | Описание | С версии |
| --- | --- | --- |
| [toJson](to-json.md) | Возвращает данные объекта строкой JSON | |

## Реализации

В модуле `main` интерфейс не реализует ни один класс. В других модулях его реализуют, например, классы:

| Класс | Описание |
| --- | --- |
| `Bitrix\Disk\Document\Models\DocumentSessionContext` | Возвращает строку JSON |
| `Bitrix\Socialnetwork\Item\Workgroup` | Возвращает массив из `toArray` и не учитывает флаги |

## Примеры

**Пример.** Класс единицы измерения реализует `Jsonable`. Код выводит строку из `toJson` и тело ответа `Engine\Response\Json` с тем же объектом. Ответ импортирован под именем `JsonResponse`, чтобы не путать его с `Web\Json`:

```php
<?php
use Bitrix\Main\Engine\Response\Json as JsonResponse;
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

$unit = new DemoUnit('kg', 'Kilogram');
$response = new JsonResponse($unit);

echo $unit->toJson() . PHP_EOL;
echo $response->getContent();
```

Код выведет:

```text
{"code":"kg","title":"Kilogram"}
"{\"code\":\"kg\",\"title\":\"Kilogram\"}"
```

Первая строка — результат `toJson`, вторая — тело ответа. Ответ `Json` закодировал строку еще раз, поэтому клиент получит строку, а не объект.

## Смотрите также

- [Arrayable](../arrayable/index.md)
- [Json::setData](../../../engine/response/json/set-data.md)
- [Web\Json::encode](../../../web/json/encode.md)
