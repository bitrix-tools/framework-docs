---
title: Закрыть файл XmlWriter::closeFile
description: Метод XmlWriter::closeFile закрывает файл, который открыл openFile. После закрытия методы записи завершаются ошибкой TypeError.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `XmlWriter::closeFile` закрывает файл, который открыл [openFile](open-file.md). Метод не дописывает закрывающие теги — закройте их методом [writeEndTag](write-end-tag.md) до вызова.

Сигнатура метода в классе `Bitrix\Main\XmlWriter`:

```php
public function closeFile()
```

## Возвращаемое значение

Метод ничего не возвращает. Если файл не открыт, метод ничего не делает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\TypeError` | Код вызвал метод второй раз после закрытия. Объект хранит закрытый указатель файла, и функция `fclose` его не принимает |

## Особенности

{% note warning "" %}

После закрытия объект хранит закрытый указатель файла. Методы записи не отличают закрытый файл от открытого и выбрасывают `\TypeError`. Чтобы продолжить запись, снова вызовите [openFile](open-file.md). Метод откроет файл, и новые теги попадут в конец файла.

{% endnote %}

## Примеры

**Пример.** Код закрывает файл, открывает его снова и дописывает тег. В блоке `finally` код удаляет файл:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;
use Bitrix\Main\XmlWriter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$path = Application::getDocumentRoot() . '/upload/demo_api_close.xml';
$writer = new XmlWriter(['file' => '/upload/demo_api_close.xml', 'charset' => 'UTF-8']);

try
{
    $writer->openFile();
    $writer->writeFullTag('unit', 'kg');
    $writer->closeFile();

    $writer->openFile();
    $writer->writeFullTag('unit', 'm');
    $writer->closeFile();

    echo File::getFileContents($path);
}
finally
{
    File::deleteFile($path);
}
```

Код выведет:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<unit>kg</unit>
<unit>m</unit>
```

## Смотрите также

- [XmlWriter::openFile](open-file.md)
- [XmlWriter::writeEndTag](write-end-tag.md)
