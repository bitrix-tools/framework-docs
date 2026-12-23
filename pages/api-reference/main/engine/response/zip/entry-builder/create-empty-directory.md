---
title: Создать пустой каталог EntryBuilder::createEmptyDirectory
description: Метод EntryBuilder::createEmptyDirectory создает элемент zip-архива ответа — пустой каталог с заданным путем.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntryBuilder::createEmptyDirectory` создает элемент архива — пустой каталог. Добавьте элемент в архив методом [Archive::addEntry](../archive/add-entry.md). Каталоги для файлов создавать не нужно. Путь файла в архиве уже содержит каталоги, например `docs/units.csv`.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Zip\EntryBuilder`:

```php
public function createEmptyDirectory(string $path): DirectoryEntry
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| path\* | `string` | Задает путь каталога в архиве, например `docs/empty/`. Ставьте `/` в конце пути — [зачем нужен символ](../directory-entry/index.md#server) |

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\Engine\Response\Zip\DirectoryEntry](../directory-entry/index.md). Методы объекта возвращают такие значения:

| Метод | Значение |
| --- | --- |
| `getPath()` | Путь, который передали в метод |
| `getSize()` | `0` |
| `getServerRelativeUrl()` | `@directory` |
| `getCrc32()` | `0` |

В списке файлов архива элемент дает строку `0 0 @directory <путь>`.

## Особенности

- Метод не проверяет путь, принимает даже пустую строку и не добавляет `/` в конец.
- Не всякая версия mod_zip поддерживает пустой каталог. Модуль `disk` добавляет пустые каталоги в архив только в облачном Битрикс24, где версия mod_zip известна. Проверьте архив с пустым каталогом на своем сервере.

## Примеры

**Пример.** Код создает пустой каталог и собирает из значений элемента строку списка файлов — так же, как это делает архив при отправке:

```php
<?php
use Bitrix\Main\Engine\Response\Zip\EntryBuilder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$directory = (new EntryBuilder())->createEmptyDirectory('docs/empty/');

echo $directory->getCrc32() . ' '
    . $directory->getSize() . ' '
    . $directory->getServerRelativeUrl() . ' '
    . $directory->getPath();
```

Код выведет `0 0 @directory docs/empty/`.

## Смотрите также

- [EntryBuilder::createFromFileId](create-from-file-id.md)
- [Archive::addEntry](../archive/add-entry.md)
