---
title: Создать элемент по ID файла EntryBuilder::createFromFileId
description: Метод EntryBuilder::createFromFileId находит файл в таблице файлов по ID и создает элемент-файл zip-архива ответа. Если файла нет, метод возвращает null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntryBuilder::createFromFileId` находит файл по ID методом `CFile::GetFileArray` и создает элемент архива. Для этого метод вызывает [createFromFileArray](create-from-file-array.md), поэтому обрабатывает облачные файлы так же.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Zip\EntryBuilder`:

```php
public function createFromFileId($fileId, ?string $path = null): ?FileEntry
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileId\* | `int` | Задает ID файла в таблице файлов. Сигнатура PHP не объявляет тип |
| path | `string` или `null` | Задает путь файла в архиве, например `docs/units.csv`. По умолчанию — `null`, и метод берет исходное имя файла |

## Возвращаемое значение

Метод возвращает объект [FileEntry](../file-entry/index.md). В объекте нет контрольной суммы, и метод [getCrc32](../file-entry/get-crc32.md) возвращает `-`.

Метод возвращает `null`, если:

- файла с таким ID нет,
- ID — массив или значение, которое после приведения к целому числу не больше нуля, например `0`,
- у файла пустой адрес `SRC`.

## Особенности

- Метод не проверяет права пользователя на файл и не проверяет, какому модулю принадлежит файл. Проверьте это в действии до вызова. Приводите ID файла из запроса к целому числу.
- Результат `null` можно передать в метод [Archive::addEntry](../archive/add-entry.md). Метод `addEntry` пропускает такой аргумент.

## Примеры

**Пример.** Код создает элемент для файла под путем `docs/units.csv` и для файла, которого нет. Для примера код сохраняет файл через `CFile` и удаляет его в конце:

```php
<?php
use Bitrix\Main\Engine\Response\Zip\EntryBuilder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$fileId = \CFile::SaveFile(
    [
        'name' => 'demo_api_units.csv',
        'type' => 'text/csv',
        'content' => "code;title\nkg;Kilogram\n",
        'MODULE_ID' => 'main',
    ],
    'demo_api'
);

try
{
    $builder = new EntryBuilder();

    $entry = $builder->createFromFileId($fileId, 'docs/units.csv');
    echo $entry->getPath() . ' ' . $entry->getSize() . ' ' . $entry->getCrc32() . PHP_EOL;

    $entry = $builder->createFromFileId($fileId);
    echo $entry->getPath() . PHP_EOL;

    var_dump($builder->createFromFileId(999999999));
}
finally
{
    \CFile::Delete($fileId);
}
```

Код выведет:

```text
docs/units.csv 23 -
demo_api_units.csv
NULL
```

Без второго аргумента путь в архиве — исходное имя файла.

## Смотрите также

- [EntryBuilder::createFromFileArray](create-from-file-array.md)
- [Archive::addEntry](../archive/add-entry.md)
- [Archive](../archive/index.md)
