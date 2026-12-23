---
title: Получить хеш файла FileRemoved::getHash
description: Метод FileRemoved::getHash возвращает хеш, под которым файл привязан к полю загрузки в сессии.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FileRemoved::getHash` возвращает хеш файла. Под этим хешем подсистема привязывает файл к полю загрузки и хранит его временные данные.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\FileRemoved`:

```php
public function getHash()
```

## Возвращаемое значение

Метод возвращает строку, которая зависит от идентификатора файла:

- сам идентификатор, если он состоит из слова `file` и цифр,
- `md5` от идентификатора, если он задан в другом формате,
- `md5` от имени файла, если идентификатор пустой.

## Особенности

Класс [File](../file/index.md) вычисляет хеш по тем же правилам. Поэтому у объектов `File` и `FileRemoved` с одинаковыми `id` и `name` одинаковый хеш.

## Примеры

**Пример.** Код выводит хеш файла, а затем хеш файла с идентификатором другого формата. Конструктор `Package` принимает только POST-запрос, поэтому для примера класс `DemoPackage` задает только `CID`.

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

echo $file->getHash() . PHP_EOL;

$otherFile = new FileRemoved(new DemoPackage($cid), [
    'id' => 'unit-15',
    'name' => 'report.pdf',
]);
var_dump($otherFile->getHash() === md5('unit-15'));
```

Код выведет:

```text
file1700000000
bool(true)
```

## Смотрите также

- [FileRemoved::getId](get-id.md)
- [FileInputUtility::checkFile](../../file-input-utility/check-file.md)
