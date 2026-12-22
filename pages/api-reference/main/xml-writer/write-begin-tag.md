---
title: Записать открывающий тег XmlWriter::writeBeginTag
description: Метод XmlWriter::writeBeginTag записывает открывающий тег с отступом и увеличивает уровень отступа для вложенных тегов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `XmlWriter::writeBeginTag` записывает открывающий тег на отдельной строке и увеличивает уровень отступа на единицу. Теги, записанные после него, получат на одну табуляцию больше. Чтобы закрыть тег, вызовите метод [writeEndTag](write-end-tag.md).

Сигнатура метода в классе `Bitrix\Main\XmlWriter`:

```php
public function writeBeginTag($code)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| code\* | `string` | Задает имя тега без угловых скобок, например `units` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает. Если файл не открыт, метод ничего не записывает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\TypeError` | Код вызвал метод после [closeFile](close-file.md). Объект хранит закрытый указатель файла, и функция `fwrite` его не принимает |
| `\ValueError` | Уровень отступа меньше нуля — в конструктор передали отрицательный `tab` или код вызвал [writeEndTag](write-end-tag.md) больше раз, чем `writeBeginTag` |

## Особенности

Метод не проверяет и не экранирует имя тега. Подробнее — в разделе [Экранирование и кодировка](index.md#escaping).

## Примеры

**Пример.** Код записывает корневой тег с вложенным тегом и выводит содержимое файла. В блоке `finally` код удаляет файл:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;
use Bitrix\Main\XmlWriter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$path = Application::getDocumentRoot() . '/upload/demo_api_begin.xml';
$writer = new XmlWriter(['file' => '/upload/demo_api_begin.xml', 'charset' => 'UTF-8']);

try
{
    $writer->openFile();
    $writer->writeBeginTag('units');
    $writer->writeFullTag('unit', 'kg');
    $writer->writeEndTag('units');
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
<units>
	<unit>kg</unit>
</units>
```

## Смотрите также

- [XmlWriter::writeEndTag](write-end-tag.md)
- [XmlWriter::writeItem](write-item.md)
