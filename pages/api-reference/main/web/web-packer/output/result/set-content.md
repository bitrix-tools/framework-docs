---
title: Задать содержимое сборки Result::setContent
description: Метод Result::setContent записывает в результат сборки строку содержимого и возвращает текущий объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::setContent` записывает в результат сборки содержимое. Вызывает его реализация вывода: `Output\Base` передает сюда строку пакета, `Output\File` у [FileController](../../file-controller/index.md) — то же содержимое после сохранения файла.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Output\Result`:

```php
public function setContent($content)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| content\* | `string`<br>`null` | Собранный код пакета |

## Возвращаемое значение

Текущий объект `Result` — для цепочки вызовов.

## Особенности

- Значение сохраняется как есть, без приведения к строке: массив или `null` останутся в объекте собой, хотя сборка передает строку.
- Метод не проверяет ни синтаксис, ни полноту кода: в объект попадает ровно то, что передали.

## Примеры

**Пример.** Код задает содержимое, читает его и очищает значение:

```php
<?php
use Bitrix\Main\Web\WebPacker\Output\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = (new Result())->setContent("console.log('demo');");
var_dump($result->getContent());

$result->setContent(null);
var_dump($result->getContent());
```

Код выведет:

```text
string(20) "console.log('demo');"
NULL
```

## Смотрите также

- [Result::getContent](get-content.md)
- [Result::setId](set-id.md)
