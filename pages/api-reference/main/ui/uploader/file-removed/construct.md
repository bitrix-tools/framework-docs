---
title: Создать объект убранного файла FileRemoved::__construct
description: Конструктор FileRemoved::__construct создает объект убранного файла и отвязывает файл от поля загрузки в сессии.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `FileRemoved::__construct` запоминает идентификатор и имя файла, вычисляет хеш и отвязывает файл от поля загрузки. Обычно подсистема загрузки сама создает объект, когда обрабатывает запрос.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\FileRemoved`:

```php
public function __construct($package, array $file)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| package\* | `Bitrix\Main\UI\Uploader\Package` | Задает пакет загрузки. Конструктор берет из него `CID` — идентификатор поля загрузки |
| file\* | `array` | Задает файл. Обязательные ключи — `id` с идентификатором файла и `name` с именем. Конструктор не сохраняет остальные ключи |

Тип параметра `package` в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Особенности

- Чтобы отвязать файл, конструктор вызывает метод [FileInputUtility::unRegisterFile](../../file-input-utility/un-register-file.md) с `CID` пакета и хешем файла. Если файл не привязан, конструктор не сообщает об этом.
- За один вызов конструктор убирает одну привязку. Если код привязал файл дважды, вторая привязка останется.
- Конструктор не удаляет файл с диска. Подробнее — в разделе [Что происходит с файлом на диске](index.md#storage).

## Примеры

**Пример.** Код передает в конструктор идентификатор и имя файла и выводит статус загрузки. Конструктор `Package` принимает только POST-запрос, поэтому для примера класс `DemoPackage` задает только `CID`.

```php
<?php
use Bitrix\Main\UI\FileInputUtility;
use Bitrix\Main\UI\Uploader\FileRemoved;
use Bitrix\Main\UI\Uploader\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoPackage extends Package
{
    public function __construct(string $cid)
    {
        $this->setCid($cid);
    }
}

$cid = FileInputUtility::instance()->registerControl('', 'demo_api_documents');

$file = new FileRemoved(new DemoPackage($cid), [
    'id' => 'file1700000000',
    'name' => 'report.pdf',
]);

echo $file->toArray()['uploadStatus'];
```

Код выведет `removed`.

## Смотрите также

- [FileInputUtility::registerControl](../../file-input-utility/register-control.md)
- [FileRemoved::toArray](to-array.md)
- [File](../file/index.md)
