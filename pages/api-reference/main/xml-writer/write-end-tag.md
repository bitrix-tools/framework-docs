---
title: Записать закрывающий тег XmlWriter::writeEndTag
description: Метод XmlWriter::writeEndTag уменьшает уровень отступа и записывает закрывающий тег. Лишний вызов при нулевом отступе завершается ошибкой ValueError.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `XmlWriter::writeEndTag` уменьшает уровень отступа на единицу и записывает закрывающий тег на отдельной строке. Метод не проверяет, что тег с таким именем открыт. Отслеживайте порядок закрытия тегов сами.

Сигнатура метода в классе `Bitrix\Main\XmlWriter`:

```php
public function writeEndTag($code)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| code\* | `string` | Задает имя тега без угловых скобок |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает. Если файл не открыт, метод ничего не записывает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\TypeError` | Код вызвал метод после [closeFile](close-file.md). Объект хранит закрытый указатель файла, и функция `fwrite` его не принимает |
| `\ValueError` | Код вызвал метод больше раз, чем [writeBeginTag](write-begin-tag.md), и уровень отступа стал меньше нуля. Функция `str_repeat` не принимает отрицательное число |

## Особенности

Метод уменьшает уровень отступа до записи и не восстанавливает его после ошибки. Если после `\ValueError` продолжить запись, следующие методы записи тоже выбросят `\ValueError`.

При записи по шагам задайте в конструкторе ключ `tab` — число тегов, которые остались открытыми с прошлого шага. Без этого ключа закрывающие теги последнего шага уведут отступ ниже нуля.

## Примеры

**Пример.** Код закрывает тег второй раз и выводит класс исключения. В блоке `finally` код удаляет файл:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;
use Bitrix\Main\XmlWriter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$path = Application::getDocumentRoot() . '/upload/demo_api_end.xml';
$writer = new XmlWriter(['file' => '/upload/demo_api_end.xml']);

try
{
    $writer->openFile();
    $writer->writeBeginTag('units');
    $writer->writeEndTag('units');
    $writer->writeEndTag('units');
}
catch (\ValueError $exception)
{
    echo get_class($exception);
}
finally
{
    $writer->closeFile();
    File::deleteFile($path);
}
```

Код выведет `ValueError`.

## Смотрите также

- [XmlWriter::writeBeginTag](write-begin-tag.md)
- [XmlWriter::__construct](construct.md)
