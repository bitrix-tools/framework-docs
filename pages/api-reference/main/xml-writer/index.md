---
title: XmlWriter — потоковая запись XML в файл
description: 'Класс Bitrix\Main\XmlWriter записывает XML в файл по частям — открывающими и закрывающими тегами, тегами со значением и вложенными массивами. Подходит для пошаговой выгрузки больших данных.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `XmlWriter` записывает XML в файл по мере получения данных и не держит документ в памяти. Класс подходит для выгрузки, которая идет в несколько шагов. Каждый шаг открывает файл, дописывает очередную часть и закрывает его. Так устроена, например, выгрузка highload-блоков в административном разделе модуля `highloadblock`.

Класс записывает только элементы со значениями. Класс не поддерживает атрибуты, секции `CDATA` и комментарии. Если они нужны, используйте расширение PHP `xmlwriter`.

Имя класса отличается от имени класса расширения `\XMLWriter` только регистром. PHP не различает регистр в именах классов, поэтому указывайте `use Bitrix\Main\XmlWriter;` или полное имя.

Код работает с классом в пять шагов.

1. Конструктор [__construct](construct.md) задает файл и настройки.
2. Метод [openFile](open-file.md) открывает файл. В новый файл метод записывает объявление XML.
3. Перед записью код проверяет методом [getErrors](get-errors.md), открылся ли файл.
4. Методы [writeBeginTag](write-begin-tag.md), [writeFullTag](write-full-tag.md), [writeItem](write-item.md) и [writeEndTag](write-end-tag.md) записывают XML.
5. Метод [closeFile](close-file.md) закрывает файл.

## Экранирование и кодировка {#escaping}

Класс экранирует значения тегов, а имена тегов записывает как есть.

- В значении класс заменяет символы `<`, `>`, `"`, `'` и `&` на `&lt;`, `&gt;`, `&quot;`, `&apos;` и `&amp;`.
- Из значения класс удаляет управляющие символы с кодами от `0x01` до `0x08`, `0x0B`, `0x0C` и от `0x0E` до `0x1F`. Табуляция и переводы строк остаются. Символ с кодом `0x00` остается в значении, и с ним XML не пройдет проверку.
- Класс не проверяет и не экранирует имя тега. Числовой ключ массива в [writeItem](write-item.md) станет тегом `<0>`, а такой XML не пройдет проверку. Передавайте только имена, допустимые в XML, например `unit` или `unit_code`.
- Если в конструктор передали ключ `lowercase` со значением `true`, класс переводит имена тегов в нижний регистр.
- Класс записывает кодировку из ключа `charset` только в объявление XML. Класс не перекодирует значения, поэтому передавайте данные в той же кодировке.

Класс пишет каждый тег с новой строки и добавляет вложенным тегам отступ табуляцией.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает объект записи в файл | |
| [openFile](open-file.md) | Открывает файл для записи | |
| [getErrors](get-errors.md) | Возвращает ошибки открытия файла | |
| [writeBeginTag](write-begin-tag.md) | Записывает открывающий тег | |
| [writeEndTag](write-end-tag.md) | Записывает закрывающий тег | |
| [writeFullTag](write-full-tag.md) | Записывает тег со значением | |
| [writeItem](write-item.md) | Записывает массив тегами | |
| [closeFile](close-file.md) | Закрывает файл | |

## Примеры {#examples}

**Пример.** Код записывает в файл список единиц измерения и выводит содержимое файла. В блоке `finally` код удаляет файл:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;
use Bitrix\Main\XmlWriter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$writer = new XmlWriter([
    'file' => '/upload/demo_api_units.xml',
    'create_file' => true,
    'charset' => 'UTF-8',
]);

try
{
    $writer->openFile();
    if ($writer->getErrors())
    {
        throw new \RuntimeException('File is not accessible');
    }

    $writer->writeBeginTag('units');
    $writer->writeItem(['code' => 'kg', 'title' => 'Kilogram'], 'unit');
    $writer->writeItem(['code' => 'm', 'title' => 'Meter & more'], 'unit');
    $writer->writeEndTag('units');
    $writer->closeFile();

    echo File::getFileContents(Application::getDocumentRoot() . '/upload/demo_api_units.xml');
}
finally
{
    File::deleteFile(Application::getDocumentRoot() . '/upload/demo_api_units.xml');
}
```

Код выведет:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<units>
	<unit>
		<code>kg</code>
		<title>Kilogram</title>
	</unit>
	<unit>
		<code>m</code>
		<title>Meter &amp; more</title>
	</unit>
</units>
```

## Наследование {#inheritance}

Класс не наследует другие классы и не реализует интерфейсы.

## Смотрите также

- [File](../io/file/index.md)
- [Error](../error/index.md)
