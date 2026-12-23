---
title: DirectoryEntry — пустой каталог в zip-архиве ответа
description: 'Класс Bitrix\Main\Engine\Response\Zip\DirectoryEntry описывает пустой каталог для ответа Archive. Метод createEmptyDirectory создает объект.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\Response\Zip`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `DirectoryEntry` описывает пустой каталог в zip-архиве [Archive](../archive/index.md). Добавьте такой элемент, если в архиве должен остаться каталог без файлов, например пустой раздел из дерева документов.

Для каталогов с файлами элемент не нужен. Путь файла в архиве уже содержит каталоги, например `docs/units.csv`.

Статический метод [createEmptyDirectory](create-empty-directory.md) создает объект. Конструктор класса закрытый (`private`). Класс финальный (`final`) — наследовать его нельзя.

Метод [EntryBuilder::createEmptyDirectory](../entry-builder/create-empty-directory.md) возвращает такой же объект. Используйте этот метод, если создаете элементы-файлы тем же объектом `EntryBuilder`.

{% note info "" %}

В пространстве имен `Bitrix\Main\IO` есть другой класс с тем же именем — [DirectoryEntry](../../../../io/directory-entry/index.md). Он работает с каталогами на диске и не относится к архиву.

{% endnote %}

## Поддержка на сервере {#server}

Модуль mod_zip веб-сервера nginx собирает архив. Не всякая версия mod_zip поддерживает пустой каталог. Модуль `disk` добавляет пустые каталоги в архив только в облачном Битрикс24, где версия mod_zip известна. Проверьте архив с пустым каталогом на своем сервере.

Ставьте `/` в конце пути каталога, например `docs/empty/`. Ни класс, ни mod_zip не добавляют этот символ. Без него часть программ, например `unzip` и встроенная распаковка PowerShell, создаст вместо каталога пустой файл.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [createEmptyDirectory](create-empty-directory.md) | Создает элемент — пустой каталог | |
| [getPath](get-path.md) | Возвращает путь каталога в архиве | |
| [getSize](get-size.md) | Возвращает размер, всегда `0` | |
| [getServerRelativeUrl](get-server-relative-url.md) | Возвращает признак каталога `@directory` вместо адреса | |
| [getCrc32](get-crc32.md) | Возвращает контрольную сумму, всегда `0` | |

Метод `createEmptyDirectory` статический. Архив вызывает остальные методы, когда строит список файлов.

## Наследование {#inheritance}

Класс реализует интерфейс [EntryInterface](../entry-interface/index.md).

## Примеры

**Пример.** Код добавляет в архив файл и пустой каталог, а затем собирает из значений элементов строки списка файлов — так же, как это делает архив при отправке:

```php
<?php
use Bitrix\Main\Engine\Response\Zip\Archive;
use Bitrix\Main\Engine\Response\Zip\DirectoryEntry;
use Bitrix\Main\Engine\Response\Zip\FileEntry;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$entries = [
    new FileEntry('docs/units.csv', '/upload/demo_api/units.csv', 23),
    DirectoryEntry::createEmptyDirectory('docs/empty/'),
];

$archive = new Archive('docs.zip');

foreach ($entries as $entry)
{
    $archive->addEntry($entry);

    echo $entry->getCrc32() . ' '
        . $entry->getSize() . ' '
        . $entry->getServerRelativeUrl() . ' '
        . $entry->getPath() . PHP_EOL;
}
```

Код выведет:

```text
- 23 /upload/demo_api/units.csv docs/units.csv
0 0 @directory docs/empty/
```

## Смотрите также

- [Archive](../archive/index.md)
- [EntryBuilder](../entry-builder/index.md)
- [FileEntry](../file-entry/index.md)
- [Zip-архив](../../../../../../framework/request-response.md#response-zip)
