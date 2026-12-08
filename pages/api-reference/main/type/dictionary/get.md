---
title: Получить значение по ключу Dictionary::get
description: Метод Dictionary::get возвращает значение словаря по ключу. Если ключа нет, метод возвращает null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Dictionary::get` возвращает значение словаря по ключу. Чтение `$dictionary['code']` работает так же.

Сигнатура метода в классе `Bitrix\Main\Type\Dictionary`:

```php
public function get($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string`, `int` | Задает ключ значения |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает значение по ключу как есть: строку, массив, объект или другой тип. Если ключа нет, метод возвращает `null` без предупреждения PHP.

Метод возвращает `null` и для ключа, который есть в словаре со значением `null`. Чтобы отличить такой ключ от отсутствующего, проверьте его через `isset($dictionary['code'])`. Для словаря `isset` возвращает `true`, если ключ есть.

## Примеры

**Пример.** Код читает параметр `unit` из строки запроса. Код создает объект запроса сам, чтобы результат не зависел от адреса страницы:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new HttpRequest(new Server($_SERVER), ['unit' => 'kg'], [], [], []);
$query = $request->getQueryList();

var_dump($query->get('unit'));
var_dump($query->get('weight'));
```

Код выведет `string(2) "kg"` и `NULL`.

## Смотрите также

- [Dictionary::set](set.md)
- [Dictionary::toArray](to-array.md)
- [HttpRequest::getQueryList](../../http-request/get-query-list.md)
