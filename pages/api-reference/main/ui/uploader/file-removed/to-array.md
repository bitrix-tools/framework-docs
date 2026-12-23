---
title: Получить данные файла массивом FileRemoved::toArray
description: Метод FileRemoved::toArray возвращает хеш, идентификатор, имя и статус убранного файла одним массивом.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FileRemoved::toArray` возвращает все данные объекта. Подсистема загрузки включает этот массив в ответ пакета и передает его в обработчик события `onPackageIsFinished`.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\FileRemoved`:

```php
public function toArray()
```

## Возвращаемое значение

Метод возвращает массив с четырьмя ключами.

| Ключ | Описание |
| --- | --- |
| hash<br>`string` | Хеш файла |
| id<br>`string` | Идентификатор файла из запроса |
| uploadStatus<br>`string` | Статус загрузки, всегда `removed` |
| name<br>`string` | Имя файла из запроса |

## Особенности

В ответе пакета подсистема добавляет к этим данным ключ `status` со значением `uploaded`. Подробнее — в разделе [Как отличить убранный файл](index.md#detect).

## Примеры

**Пример.** Код создает объект и выводит его данные в формате JSON. Конструктор `Package` принимает только POST-запрос, поэтому для примера класс `DemoPackage` задает только `CID`.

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

echo json_encode($file->toArray());
```

Код выведет:

```text
{"hash":"file1700000000","id":"file1700000000","uploadStatus":"removed","name":"report.pdf"}
```

## Смотрите также

- [FileRemoved::getHash](get-hash.md)
- [FileRemoved::isUploaded](is-uploaded.md)
