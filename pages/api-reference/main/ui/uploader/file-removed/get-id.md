---
title: Получить идентификатор файла FileRemoved::getId
description: Метод FileRemoved::getId возвращает идентификатор убранного файла из запроса загрузки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FileRemoved::getId` возвращает идентификатор файла из запроса. Поле загрузки создает этот идентификатор в браузере. Не передавайте его в `CFile` — это не идентификатор файла в файловом хранилище.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\FileRemoved`:

```php
public function getId()
```

## Возвращаемое значение

Метод без изменений возвращает значение ключа `id`, которое передали в [конструктор](construct.md).

## Примеры

**Пример.** Код создает объект и выводит идентификатор файла. Конструктор `Package` принимает только POST-запрос, поэтому для примера класс `DemoPackage` задает только `CID`.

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

echo $file->getId();
```

Код выведет `file1700000000`.

## Смотрите также

- [FileRemoved::getHash](get-hash.md)
- [FileRemoved::getName](get-name.md)
