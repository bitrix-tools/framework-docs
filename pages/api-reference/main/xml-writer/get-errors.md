---
title: Получить ошибки открытия файла XmlWriter::getErrors
description: Метод XmlWriter::getErrors возвращает массив объектов Error с ошибками открытия файла.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `XmlWriter::getErrors` возвращает ошибки, которые накопил объект. Только метод [openFile](open-file.md) добавляет ошибку, когда не может открыть файл. Класс не собирает ошибки записи тегов.

Сигнатура метода в классе `Bitrix\Main\XmlWriter`:

```php
public function getErrors()
```

## Возвращаемое значение

Метод возвращает массив объектов [Bitrix\Main\Error](../error/index.md). Если ошибок нет, метод возвращает пустой массив.

| Код ошибки | Текст | Когда возникает |
| --- | --- | --- |
| `XML_FILE_NOT_ACCESSIBLE` | `File not accessible.` | В конструктор не передали ключ `file` или файл не открылся |

## Примеры

**Пример.** Код создает объект без ключа `file`, открывает файл и выводит код ошибки:

```php
<?php
use Bitrix\Main\XmlWriter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$writer = new XmlWriter([]);
$writer->openFile();

foreach ($writer->getErrors() as $error)
{
    echo $error->getCode();
}
```

Код выведет `XML_FILE_NOT_ACCESSIBLE`.

## Смотрите также

- [XmlWriter::openFile](open-file.md)
- [Error](../error/index.md)
