---
title: Записать массив тегами XmlWriter::writeItem
description: Метод XmlWriter::writeItem записывает массив тегами — ключ становится именем тега, вложенный массив становится вложенными тегами. Массив можно обернуть тегом.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `XmlWriter::writeItem` записывает массив тегами. Ключ элемента становится именем тега. Метод записывает значение-массив вложенными тегами, а остальные значения — методом [writeFullTag](write-full-tag.md).

Сигнатура метода в классе `Bitrix\Main\XmlWriter`:

```php
public function writeItem(array $item, $wrapperTag = '')
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| item\* | `array` | Задает данные. Ключи — имена тегов, значения — строки, числа или вложенные массивы |
| wrapperTag | `string` | Задает имя тега, которым метод обернет весь массив. По умолчанию — пустая строка, без обертки |

## Возвращаемое значение

Метод ничего не возвращает. Если файл не открыт, метод ничего не записывает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\TypeError` | Код вызвал метод после [closeFile](close-file.md). Методы записи, которые вызывает `writeItem`, получают закрытый указатель файла |
| `\ValueError` | Уровень отступа меньше нуля. Подробнее — на странице [writeEndTag](write-end-tag.md) |

## Особенности

- Метод не проверяет ключи массива. В массиве-списке ключи — номера, поэтому метод запишет теги `<0>`, `<1>`, и такой XML не пройдет проверку. Чтобы записать список одинаковых тегов, вызовите метод для каждого элемента с оберткой, например `writeItem($unit, 'unit')`.
- Метод не записывает атрибуты тегов.

## Примеры

**Пример.** Код записывает единицу измерения с вложенным массивом переводов и оборачивает ее тегом `unit`. В блоке `finally` код удаляет файл:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;
use Bitrix\Main\XmlWriter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$path = Application::getDocumentRoot() . '/upload/demo_api_item.xml';
$writer = new XmlWriter(['file' => '/upload/demo_api_item.xml', 'charset' => 'UTF-8']);

$unit = [
    'code' => 'kg',
    'titles' => [
        'en' => 'Kilogram',
        'de' => 'Kilogramm',
    ],
];

try
{
    $writer->openFile();
    $writer->writeItem($unit, 'unit');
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
<unit>
	<code>kg</code>
	<titles>
		<en>Kilogram</en>
		<de>Kilogramm</de>
	</titles>
</unit>
```

## Смотрите также

- [XmlWriter::writeFullTag](write-full-tag.md)
- [XmlWriter::writeBeginTag](write-begin-tag.md)
