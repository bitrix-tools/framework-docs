---
title: Проверить, пуст ли архив Archive::isEmpty
description: Метод Archive::isEmpty возвращает true, если в zip-архив ответа не добавили ни одного элемента. Проверьте архив этим методом до отправки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Archive::isEmpty` проверяет, есть ли в архиве элементы. Вызовите его до отправки ответа, потому что клиент не получит пустой архив.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Zip\Archive`:

```php
public function isEmpty(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если в архив не добавили ни одного элемента. Если есть хотя бы один элемент, метод возвращает `false`. Пустой каталог — тоже элемент.

## Особенности

- Метод проверяет только список элементов и не проверяет, есть ли файлы на сервере.
- Метод `send` для пустого архива не добавляет заголовок `Content-Disposition` и не записывает список файлов, но заголовок `X-Archive-Files` остается. Подробнее о том, что получает клиент, — в разделе [Что нужно на сервере](index.md#server).

## Примеры

**Пример.** Код проверяет новый архив и архив с пустым каталогом:

```php
<?php
use Bitrix\Main\Engine\Response\Zip\Archive;
use Bitrix\Main\Engine\Response\Zip\EntryBuilder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$archive = new Archive('units.zip');
var_dump($archive->isEmpty());

$archive->addEntry((new EntryBuilder())->createEmptyDirectory('units/'));
var_dump($archive->isEmpty());
```

Код выведет:

```text
bool(true)
bool(false)
```

Пример на странице [Archive](index.md) показывает, как действие контроллера возвращает ошибку вместо пустого архива.

## Смотрите также

- [Archive::addEntry](add-entry.md)
- [Archive](index.md)
