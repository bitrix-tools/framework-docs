---
title: Проверить, пуст ли словарь Dictionary::isEmpty
description: Метод Dictionary::isEmpty проверяет, что в словаре нет ни одного значения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 15.5.9

{% endnote %}

Метод `Dictionary::isEmpty` проверяет, что в словаре нет ни одного значения.

Сигнатура метода в классе `Bitrix\Main\Type\Dictionary`:

```php
public function isEmpty()
```

## Возвращаемое значение

Метод возвращает `true`, если в словаре нет значений, и `false`, если есть хотя бы одно. Словарь с пустыми значениями, например `['note' => '']`, метод не считает пустым.

## Примеры

**Пример.** Код проверяет, пришли ли в запрос параметры POST. Код создает объект запроса сам, чтобы результат не зависел от адреса страницы:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new HttpRequest(new Server($_SERVER), ['unit' => 'kg'], [], [], []);

var_dump($request->getPostList()->isEmpty());
var_dump($request->getQueryList()->isEmpty());
```

Код выведет `bool(true)` и `bool(false)`.

## Смотрите также

- [Dictionary::clear](clear.md)
- [HttpRequest::getPostList](../../http-request/get-post-list.md)
