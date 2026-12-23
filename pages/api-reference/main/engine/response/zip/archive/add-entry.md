---
title: Добавить элемент в архив Archive::addEntry
description: Метод Archive::addEntry добавляет в zip-архив ответа файл или пустой каталог. Метод пропускает элемент другого класса без ошибки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Archive::addEntry` добавляет элемент в конец списка файлов архива. Элемент — файл или пустой каталог. Создайте его методами [EntryBuilder](../entry-builder/index.md).

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Zip\Archive`:

```php
public function addEntry($archiveEntry): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| archiveEntry\* | [Bitrix\Main\Engine\Response\Zip\EntryInterface](../entry-interface/index.md) или `Bitrix\Main\Engine\Response\Zip\ArchiveEntry` | Задает элемент архива — объект [FileEntry](../file-entry/index.md), [DirectoryEntry](../directory-entry/index.md) или объект другого класса с интерфейсом `EntryInterface`. Класс `ArchiveEntry` устарел |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод пропускает аргумент другого типа, например `null` или строку. Архив не меняется, и метод не выбрасывает исключение. Поэтому результат [EntryBuilder::createFromFileId](../entry-builder/create-from-file-id.md) можно передать без проверки. Для файла, которого нет, метод `addEntry` получит `null`. Чтобы узнать, добавился ли элемент, проверьте архив методом [isEmpty](is-empty.md) или проверьте результат `createFromFileId` до вызова.
- Метод не проверяет повторы. Если добавить один и тот же элемент дважды, он попадет в список файлов двумя строками.
- Порядок строк в списке файлов совпадает с порядком вызовов `addEntry`.
- Метод не проверяет, есть ли файл на сервере и есть ли у пользователя права на него. Проверьте права в действии до вызова.

## Примеры

**Пример.** Код добавляет в архив результат `createFromFileId` для файла, которого нет, а затем файл с известным адресом. Метод [isEmpty](is-empty.md) показывает, изменился ли архив:

```php
<?php
use Bitrix\Main\Engine\Response\Zip\Archive;
use Bitrix\Main\Engine\Response\Zip\EntryBuilder;
use Bitrix\Main\Engine\Response\Zip\FileEntry;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$archive = new Archive('units.zip');

$archive->addEntry((new EntryBuilder())->createFromFileId(999999999));
var_dump($archive->isEmpty());

$archive->addEntry(new FileEntry('units/readme.txt', '/upload/demo_api/readme.txt', 5));
var_dump($archive->isEmpty());
```

Код выведет:

```text
bool(true)
bool(false)
```

Файла с ID `999999999` нет, поэтому `createFromFileId` вернул `null`, и метод `addEntry` не изменил архив.

## Смотрите также

- [Archive::isEmpty](is-empty.md)
- [EntryBuilder](../entry-builder/index.md)
- [FileEntry](../file-entry/index.md)
