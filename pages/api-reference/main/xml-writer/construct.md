---
title: Создать объект записи XML XmlWriter::__construct
description: Конструктор XmlWriter задает файл от корня сайта, кодировку, отступ и регистр тегов. С ключом create_file конструктор сразу удаляет существующий файл.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `XmlWriter::__construct` создает объект записи XML и запоминает настройки. Конструктор не открывает файл — это делает метод [openFile](open-file.md).

Сигнатура метода в классе `Bitrix\Main\XmlWriter`:

```php
public function __construct(array $params)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| params\* | `array` | Задает настройки записи. Ключи описаны ниже |

Ключи `params`:

| Ключ | Тип | Описание |
| --- | --- | --- |
| `file` | `string` | Задает путь к файлу от корня сайта, например `/upload/export.xml`. Конструктор добавляет к пути корень сайта из `Application::getContext()->getServer()->getDocumentRoot()`. Без этого ключа метод [openFile](open-file.md) не откроет файл |
| `create_file` | `bool` | Если равен `true`, конструктор сразу удаляет существующий файл, если файл доступен для записи. Тогда метод [openFile](open-file.md) создаст файл заново |
| `charset` | `string` | Задает кодировку для объявления XML. По умолчанию — константа `SITE_CHARSET` |
| `lowercase` | `bool` | Если равен `true`, класс переводит имена тегов в нижний регистр. По умолчанию — `false` |
| `tab` | `int` | Задает начальный уровень отступа — число табуляций перед первым тегом. По умолчанию — `0`. С отрицательным значением методы записи выбрасывают `\ValueError` |

## Особенности

- Конструктор не проверяет путь из `file`. Не передавайте в этот ключ данные из запроса.
- Без ключа `create_file` метод [openFile](open-file.md) дописывает данные в конец существующего файла и не записывает объявление XML.
- Ключ `tab` нужен при записи по шагам. Если файл уже содержит открытые теги, задайте их число, и новые теги получат правильный отступ.

## Примеры

**Пример.** Код записывает файл в два шага, как пошаговая выгрузка. Первый объект создает файл и открывает корневой тег. Второй объект дописывает файл с отступом в один уровень и закрывает тег. В блоке `finally` код удаляет файл:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;
use Bitrix\Main\XmlWriter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$path = Application::getDocumentRoot() . '/upload/demo_api_steps.xml';

try
{
    $firstStep = new XmlWriter(['file' => '/upload/demo_api_steps.xml', 'create_file' => true]);
    $firstStep->openFile();
    $firstStep->writeBeginTag('units');
    $firstStep->writeFullTag('unit', 'kg');
    $firstStep->closeFile();

    $lastStep = new XmlWriter(['file' => '/upload/demo_api_steps.xml', 'tab' => 1]);
    $lastStep->openFile();
    $lastStep->writeFullTag('unit', 'm');
    $lastStep->writeEndTag('units');
    $lastStep->closeFile();

    echo File::getFileContents($path);
}
finally
{
    File::deleteFile($path);
}
```

На сайте в кодировке UTF-8 код выведет:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<units>
	<unit>kg</unit>
	<unit>m</unit>
</units>
```

## Смотрите также

- [XmlWriter::openFile](open-file.md)
- [XmlWriter::closeFile](close-file.md)
