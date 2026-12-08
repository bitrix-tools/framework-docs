---
title: Получить данные для JSON Page::jsonSerialize
description: Метод Page::jsonSerialize возвращает данные, которые json_encode и ответы контроллера записывают в JSON.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Page::jsonSerialize` возвращает данные для кодирования в JSON. Функция `json_encode` и классы ответов [Json](../../json/index.md) и [AjaxJson](../../ajax-json/index.md) вызывают его сами. Метод входит в интерфейс `JsonSerializable`.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\DataType\Page`:

```php
public function jsonSerialize(): array
```

## Возвращаемое значение

Метод возвращает тот же массив, что и [toArray](to-array.md), — записи страницы под ключом-идентификатором. Общего числа записей в массиве нет.

## Примеры

**Пример.** Код записывает страницу в ответ `Json`:

```php
<?php
use Bitrix\Main\Engine\Response\DataType\Page;
use Bitrix\Main\Engine\Response\Json;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$page = new Page('units', ['kg', 'g'], 5);
$response = new Json($page);

echo $response->getContent();
```

Код выведет `{"units":["kg","g"]}`.

## Смотрите также

- [Page::toArray](to-array.md)
- [Json::setData](../../json/set-data.md)
