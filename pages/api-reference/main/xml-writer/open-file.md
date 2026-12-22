---
title: Открыть файл для записи XmlWriter::openFile
description: Метод XmlWriter::openFile создает каталоги и открывает файл для дописывания. В новый файл метод записывает объявление XML. Если файл не открылся, getErrors вернет ошибку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `XmlWriter::openFile` открывает для записи в конец файл, который задали в конструкторе. Если файла нет, метод создает его и записывает объявление XML с кодировкой из ключа `charset`.

Сигнатура метода в классе `Bitrix\Main\XmlWriter`:

```php
public function openFile()
```

## Возвращаемое значение

Метод ничего не возвращает. Если открыть файл не удалось, метод добавляет ошибку `XML_FILE_NOT_ACCESSIBLE`. Перед записью проверьте ошибки методом [getErrors](get-errors.md).

## Особенности

- Если каталогов из пути нет, метод создает их функцией `CheckDirPath`.
- Метод открывает файл в режиме дописывания. Метод не очищает существующий файл и не записывает в него объявление XML. Чтобы начать файл заново, передайте в конструктор ключ `create_file` со значением `true`.
- Метод устанавливает файлу права из константы `BX_FILE_PERMISSIONS`.
- Метод добавляет ошибку в двух случаях — если в конструктор не передали ключ `file` или если функция `fopen` не открыла файл. Во втором случае PHP выдает и свое предупреждение.
- Если файл не открыт, методы записи ничего не делают и не сообщают об этом. После вызова [closeFile](close-file.md) методы записи выбрасывают `\TypeError`.
- Если путь в ключе `file` заканчивается на `/`, метод создает каталог с таким именем, а функция `fopen` не открывает его. Тогда метод добавляет ошибку `XML_FILE_NOT_ACCESSIBLE`.

## Примеры

**Пример.** Код открывает файл, записывает тег и выводит содержимое. В блоке `finally` код удаляет файл:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;
use Bitrix\Main\XmlWriter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$path = Application::getDocumentRoot() . '/upload/demo_api_open.xml';
$writer = new XmlWriter(['file' => '/upload/demo_api_open.xml', 'charset' => 'UTF-8']);

try
{
    $writer->openFile();
    $writer->writeFullTag('unit', 'kg');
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
```

## Смотрите также

- [XmlWriter::__construct](construct.md)
- [XmlWriter::getErrors](get-errors.md)
- [XmlWriter::closeFile](close-file.md)
