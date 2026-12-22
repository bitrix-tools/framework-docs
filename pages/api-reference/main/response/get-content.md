---
title: Получить тело ответа Response::getContent
description: Метод Response::getContent возвращает тело ответа строкой или null, если тело еще не задано.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Response::getContent` возвращает тело ответа, которое задали методы [setContent](set-content.md) и [appendContent](append-content.md).

Сигнатура метода в классе `Bitrix\Main\Response`:

```php
public function getContent()
```

## Возвращаемое значение

Метод возвращает строку. Если тело еще не задано, метод возвращает `null`. После вызова `setContent(null)` метод возвращает пустую строку.

Метод не возвращает текст, который страница вывела через `echo` в буфер. Такой текст попадает в ответ, только когда его добавит метод [Application::end](../application/end.md).

## Примеры

**Пример.** Код выводит тело нового ответа до и после вызова `setContent`:

```php
<?php
use Bitrix\Main\HttpResponse;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$response = new HttpResponse();

var_dump($response->getContent());

$response->setContent('Unit: kg');

var_dump($response->getContent());
```

Код выведет:

```text
NULL
string(8) "Unit: kg"
```

## Смотрите также

- [Response::setContent](set-content.md)
- [Response::appendContent](append-content.md)
