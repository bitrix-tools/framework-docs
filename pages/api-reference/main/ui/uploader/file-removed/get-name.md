---
title: Получить имя файла FileRemoved::getName
description: Метод FileRemoved::getName возвращает имя убранного файла из запроса загрузки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FileRemoved::getName` возвращает имя файла, которое прислал браузер.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\FileRemoved`:

```php
public function getName()
```

## Возвращаемое значение

Метод без изменений возвращает значение ключа `name`, которое передали в [конструктор](construct.md).

## Особенности

Имя приходит из запроса, и класс не проверяет его. При выводе в HTML экранируйте имя функцией `htmlspecialcharsbx`. Не используйте его в пути к файлу.

## Примеры

**Пример.** Код создает объект и выводит имя файла. Конструктор `Package` принимает только POST-запрос, поэтому для примера класс `DemoPackage` задает только `CID`.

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

echo htmlspecialcharsbx($file->getName());
```

Код выведет `report.pdf`.

## Смотрите также

- [FileRemoved::getId](get-id.md)
- [FileRemoved::toArray](to-array.md)
