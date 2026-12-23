---
title: Создать объект EntryBuilder::__construct
description: Конструктор EntryBuilder::__construct создает объект для построения элементов zip-архива ответа. Аргументов у конструктора нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `EntryBuilder::__construct` создает объект, который строит элементы для архива [Archive](../archive/index.md). Конструктор не принимает аргументов и не меняет состояние объекта. Один объект можно использовать для любого числа элементов.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Zip\EntryBuilder`:

```php
public function __construct()
```

## Возвращаемое значение

Конструктор создает объект `EntryBuilder`.

## Примеры

**Пример.** Код создает объект и строит им два пустых каталога:

```php
<?php
use Bitrix\Main\Engine\Response\Zip\EntryBuilder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$builder = new EntryBuilder();

foreach (['units/', 'prices/'] as $path)
{
    echo $builder->createEmptyDirectory($path)->getPath() . PHP_EOL;
}
```

Код выведет:

```text
units/
prices/
```

## Смотрите также

- [EntryBuilder::createFromFileId](create-from-file-id.md)
- [EntryBuilder::createFromFileArray](create-from-file-array.md)
- [EntryBuilder::createEmptyDirectory](create-empty-directory.md)
