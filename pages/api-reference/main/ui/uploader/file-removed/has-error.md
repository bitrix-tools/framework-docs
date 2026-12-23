---
title: Проверить, есть ли ошибки FileRemoved::hasError
description: Метод FileRemoved::hasError всегда возвращает false — у убранного файла не бывает ошибок загрузки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FileRemoved::hasError` нужен, чтобы пакет загрузки обрабатывал объекты `FileRemoved` и [File](../file/index.md) одинаково.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\FileRemoved`:

```php
public function hasError()
```

## Возвращаемое значение

Метод всегда возвращает `false`.

## Особенности

Класс не объявляет методы `getErrorMessage` и `getErrorCollection`, которые есть у `File`. Вызывайте их, только если `hasError` вернул `true` или объект относится к классу `File`.

## Примеры

**Пример.** Код создает объект и проверяет ошибки. Конструктор `Package` принимает только POST-запрос, поэтому для примера класс `DemoPackage` задает только `CID`.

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

var_dump($file->hasError());
```

Код выведет `bool(false)`.

## Смотрите также

- [FileRemoved::isUploaded](is-uploaded.md)
- [File](../file/index.md)
