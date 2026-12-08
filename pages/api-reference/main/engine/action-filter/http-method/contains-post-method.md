---
title: Проверить, разрешен ли метод POST HttpMethod::containsPostMethod
description: Метод HttpMethod::containsPostMethod возвращает true, если фильтр разрешает HTTP-метод POST. По нему контроллер решает, добавлять ли фильтр Csrf.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpMethod::containsPostMethod` проверяет, есть ли `POST` в списке разрешенных методов фильтра. Контроллер вызывает метод, когда собирает префильтры действия.

Если какой-то фильтр `HttpMethod` разрешает `POST`, в префильтрах нет [Csrf](../csrf/index.md) и запрос пришел методом `POST`, контроллер сам добавляет фильтр `Csrf`. Контроллер не учитывает при этой проверке фильтры из ключа `+prefilters`. Ключи `-prefilters` и `-filters` контроллер применяет после этой проверки, поэтому они могут убрать добавленный `Csrf`.

Сигнатура метода в классе `Bitrix\Main\Engine\ActionFilter\HttpMethod`:

```php
public function containsPostMethod()
```

## Возвращаемое значение

Метод возвращает `true`, если в списке разрешенных методов есть строка `POST`. Иначе метод возвращает `false`.

## Особенности

Метод сравнивает значения строго, с учетом регистра. Для фильтра `new HttpMethod(['post'])` метод вернет `false`, и контроллер не добавит `Csrf` к POST-запросу. Такой фильтр не пропустит и сам POST-запрос, потому что фильтр сравнивает с учетом регистра и метод запроса.

## Примеры

**Пример.** Код проверяет три фильтра — по умолчанию, с методом `POST` и с методом в нижнем регистре:

```php
<?php
use Bitrix\Main\Engine\ActionFilter\HttpMethod;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump((new HttpMethod())->containsPostMethod());
var_dump((new HttpMethod([HttpMethod::METHOD_GET, HttpMethod::METHOD_POST]))->containsPostMethod());
var_dump((new HttpMethod(['post']))->containsPostMethod());
```

Код выведет `bool(false)`, `bool(true)` и `bool(false)`.

## Смотрите также

- [Csrf](../csrf/index.md)
- [Фильтры по умолчанию](../../../../../framework/pre-post-filters.md#default-filters)
