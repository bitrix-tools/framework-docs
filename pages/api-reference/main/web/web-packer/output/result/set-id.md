---
title: Задать ID файла сборки Result::setId
description: Метод Result::setId записывает в результат сборки идентификатор файла и возвращает текущий объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::setId` записывает в результат сборки ID файла. Вызывают его реализации вывода, которые сохраняют пакет в файл, — например `Output\File` у [FileController](../../file-controller/index.md).

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Output\Result`:

```php
public function setId($id)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `int`<br>`null` | Идентификатор файла в `b_file` |

## Возвращаемое значение

Текущий объект `Result` — для цепочки вызовов.

## Особенности

- Значение сохраняется как есть, без приведения типа: строка останется строкой, как и в базовом классе `\Bitrix\Main\Result`.
- Метод не записывает файл и не проверяет запись в `b_file`: он только запоминает идентификатор.

## Примеры

**Пример.** Код задает ID числом и строкой и выводит, что хранится в объекте:

```php
<?php
use Bitrix\Main\Web\WebPacker\Output\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = (new Result())->setId(42);
var_dump($result->getId());

$result->setId('42');
var_dump($result->getId());
```

Код выведет:

```text
int(42)
string(2) "42"
```

## Смотрите также

- [Result::getId](get-id.md)
- [Result::setContent](set-content.md)
