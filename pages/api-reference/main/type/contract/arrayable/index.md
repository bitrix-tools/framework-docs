---
title: Arrayable — объект, который отдает свои данные массивом
description: Интерфейс Bitrix\Main\Type\Contract\Arrayable описывает объект, который возвращает свои данные массивом. Ответ JSON ядра вызывает его метод toArray, когда кодирует данные.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Type\Contract`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `Arrayable` реализуют объекты данных, которые нужно отдать клиенту в формате JSON. Метод [toArray](to-array.md) задает, какие данные объекта попадут в ответ.

Ответы [Json](../../../engine/response/json/index.md) и [AjaxJson](../../../engine/response/ajax-json/index.md) вызывают `toArray`, когда кодируют данные. Объект может лежать на любой глубине вложенных массивов. Поэтому действие [контроллера](../../../engine/controller/index.md) может вернуть объект `Arrayable` или массив таких объектов вместо готового массива. Модуль `rest` тоже вызывает `toArray`, когда действие работает как REST-метод.

Подробнее о контроллерах — в статье [Контроллеры](../../../../../framework/controllers.md).

## Методы интерфейса

| Метод | Описание | С версии |
| --- | --- | --- |
| [toArray](to-array.md) | Возвращает данные объекта массивом | |

## Реализации

В модуле `main` интерфейс реализует класс:

| Класс | Описание |
| --- | --- |
| [Engine\Response\DataType\Page](../../../engine/response/data-type/page/index.md) | Передает записи страницы списка из действия контроллера. Метод [toArray](../../../engine/response/data-type/page/to-array.md) возвращает записи под ключом-идентификатором списка |

## Примеры

**Пример.** Класс единицы измерения реализует `Arrayable`. Код записывает объект в ответ `AjaxJson` и выводит тело ответа:

```php
<?php
use Bitrix\Main\Engine\Response\AjaxJson;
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

$response = new AjaxJson(['unit' => new DemoUnit('kg', 'Kilogram')]);

echo $response->getContent();
```

Код выведет `{"status":"success","data":{"unit":{"code":"kg","title":"Kilogram"}},"errors":[]}`.

## Смотрите также

- [Json::setData](../../../engine/response/json/set-data.md)
- [AjaxJson](../../../engine/response/ajax-json/index.md)
- [Page](../../../engine/response/data-type/page/index.md)
- [Контроллеры](../../../../../framework/controllers.md)
