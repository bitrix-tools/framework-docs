---
title: Записать тег со значением XmlWriter::writeFullTag
description: Метод XmlWriter::writeFullTag записывает тег со значением одной строкой. Метод экранирует значение, а пустое значение записывает пустым тегом.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `XmlWriter::writeFullTag` записывает одной строкой открывающий тег, значение и закрывающий тег. Метод не меняет уровень отступа.

Сигнатура метода в классе `Bitrix\Main\XmlWriter`:

```php
public function writeFullTag($code, $value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| code\* | `string` | Задает имя тега без угловых скобок |
| value\* | `string` | Задает значение тега. PHP приведет число к строке |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод ничего не возвращает. Если файл не открыт, метод ничего не записывает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\TypeError` | Код вызвал метод после [closeFile](close-file.md). Объект хранит закрытый указатель файла, и функция `fwrite` его не принимает |
| `\ValueError` | Уровень отступа меньше нуля — в конструктор передали отрицательный `tab` или код вызвал [writeEndTag](write-end-tag.md) больше раз, чем [writeBeginTag](write-begin-tag.md) |

## Особенности

- Метод экранирует значение и очищает его от управляющих символов. Подробнее — в разделе [Экранирование и кодировка](index.md#escaping).
- Если после удаления пробелов по краям значение пустое, метод записывает пустой тег, например `<comment />`. Метод не сохраняет значение только из пробелов. Значение `'0'` не пустое, и метод записывает его как есть.
- Метод сохраняет пробелы по краям непустого значения.

## Примеры

**Пример.** Код записывает теги с обычным значением, со спецсимволами и с пустым значением. В блоке `finally` код удаляет файл:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;
use Bitrix\Main\XmlWriter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$path = Application::getDocumentRoot() . '/upload/demo_api_full.xml';
$writer = new XmlWriter(['file' => '/upload/demo_api_full.xml', 'charset' => 'UTF-8']);

try
{
    $writer->openFile();
    $writer->writeFullTag('code', 'kg');
    $writer->writeFullTag('title', 'Weight <net> & "gross"');
    $writer->writeFullTag('comment', ' ');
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
<code>kg</code>
<title>Weight &lt;net&gt; &amp; &quot;gross&quot;</title>
<comment />
```

## Смотрите также

- [XmlWriter::writeItem](write-item.md)
- [XmlWriter::writeBeginTag](write-begin-tag.md)
