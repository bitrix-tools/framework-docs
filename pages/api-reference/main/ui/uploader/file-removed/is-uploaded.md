---
title: Проверить, обработан ли файл FileRemoved::isUploaded
description: Метод FileRemoved::isUploaded всегда возвращает true, чтобы пакет загрузки учел убранный файл как обработанный.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FileRemoved::isUploaded` сообщает пакету загрузки, что ждать данные файла не нужно. Убранный файл входит в число обработанных, и пакет может завершиться.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\FileRemoved`:

```php
public function isUploaded()
```

## Возвращаемое значение

Метод всегда возвращает `true`.

## Особенности

Значение `true` не означает, что файл загружен. Чтобы отличить убранный файл, проверьте тип объекта оператором `instanceof` или ключ `uploadStatus` из результата [toArray](to-array.md).

## Примеры

**Пример.** Код вызывает метод и проверяет, что файл убран. Конструктор `Package` принимает только POST-запрос, поэтому для примера класс `DemoPackage` задает только `CID`.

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

var_dump($file->isUploaded());
var_dump($file instanceof FileRemoved);
```

Код выведет:

```text
bool(true)
bool(true)
```

## Смотрите также

- [FileRemoved::hasError](has-error.md)
- [Как отличить убранный файл](index.md#detect)
