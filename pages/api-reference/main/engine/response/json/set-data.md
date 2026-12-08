---
title: Записать данные в ответ Json::setData
description: Метод Json::setData кодирует данные в JSON с флагами из конструктора и заменяет тело HTTP-ответа.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Json::setData` кодирует данные в строку JSON и заменяет ею тело ответа. Конструктор вызывает этот метод для данных из первого аргумента. Метод берет флаги `json_encode` из второго аргумента конструктора.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Json`:

```php
public function setData($data)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `mixed` | Задает данные — массив, скалярное значение, `null` или объект |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает текущий объект ответа.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Метод [Web\Json::encode](../../../web/json/encode.md) не смог закодировать данные, например строку с некорректным UTF-8. Сообщение начинается с `JSON error:` |

## Особенности

Перед кодированием метод обходит массивы и объекты `Traversable` и заменяет значения:

| Значение | Результат в JSON |
| --- | --- |
| `Bitrix\Main\Type\DateTime` | Строка в формате ISO 8601, например `"2026-12-04T10:00:00+03:00"` |
| `Bitrix\Main\Type\Date` | Строка в формате ISO 8601. К полуночи метод добавляет смещение часового пояса сервера в секундах. Например, при смещении сервера `+03:00` дата `2026-12-04` превращается в `"2026-12-04T03:00:00+03:00"` |
| `Bitrix\Main\Web\Uri` | Строка адреса из метода `getUri` |
| `Bitrix\Main\UI\PageNavigation` | Объект с ключами `currentPage`, `pageSize`, `recordCount` |
| `JsonSerializable` | Результат метода `jsonSerialize` |
| `Bitrix\Main\Type\Contract\Arrayable` | Результат метода `toArray` |
| `Bitrix\Main\Type\Contract\Jsonable` | Строка JSON из метода `toJson`, закодированная еще раз. Клиент получит строку, а не объект, например `"{\"a\":1}"` |

По умолчанию флаги кодирования равны `0`. Метод записывает кириллицу кодами `\uXXXX` и экранирует символ `/`. Чтобы записать кириллицу как есть, передайте флаг `JSON_UNESCAPED_UNICODE` вторым аргументом конструктора.

## Примеры

**Пример 1.** Код записывает в ответ массив с кириллицей, датой и адресом. Флаги конструктора отключают экранирование кириллицы и символа `/`:

```php
<?php
use Bitrix\Main\Engine\Response\Json;
use Bitrix\Main\Type\DateTime;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$response = new Json(null, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES);
$response->setData([
    'title' => 'Килограмм',
    'updated' => new DateTime('2026-12-04 10:00:00', 'Y-m-d H:i:s'),
    'url' => new Uri('/units/kg/'),
]);

echo $response->getContent();
```

Код выведет `{"title":"Килограмм","updated":"2026-12-04T10:00:00+03:00","url":"/units/kg/"}`. Смещение часового пояса зависит от настроек сервера.

**Пример 2.** Код записывает в ответ данные постраничной навигации. Без флагов конструктора символ `/` экранируется:

```php
<?php
use Bitrix\Main\Engine\Response\Json;
use Bitrix\Main\UI\PageNavigation;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$navigation = new PageNavigation('units');
$navigation->setPageSize(20);
$navigation->setRecordCount(55);

$response = new Json();
$response->setData(['path' => '/units/', 'nav' => $navigation]);

echo $response->getContent();
```

Код выведет `{"path":"\/units\/","nav":{"currentPage":1,"pageSize":20,"recordCount":55}}`.

## Смотрите также

- [Json](index.md)
- [Web\Json::encode](../../../web/json/encode.md)
