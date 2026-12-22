---
title: Удалить файл по ID File::removeById
description: Статический метод Output\File::removeById удаляет запись файла и сам файл по идентификатору через CFile::Delete.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::removeById` удаляет файл портала по ID: запись в `b_file` и файл на диске.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Output\File`:

```php
public static function removeById($id)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `int` | ID файла в `b_file` |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод статический: объект вывода для удаления не нужен.
- Удаление выполняет `CFile::Delete`. Если записи с таким ID нет, метод ничего не меняет и ошибки не вызывает.
- Метод удаляет любой файл портала, а не только сборку WebPacker. Передавайте ID из своей сборки, чтобы не удалить чужой файл.
- Тот же эффект дает [remove](remove.md) у объекта с заданным ID.

## Примеры

**Пример.** Код собирает файл, удаляет его по ID и проверяет запись:

```php
<?php
use Bitrix\Main\Web\WebPacker\FileController;
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Output\File;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$controller = (new FileController())
    ->configureFile(null, 'main', 'demo_webpacker', 'demo_file.js')
    ->addModule(
        new Module(
            'demo.module',
            (new Package())->addAsset(
                (new JsAsset())->setContent("console.log('demo');")
            )
        )
    );

try
{
    $id = $controller->build()->getId();

    echo 'Файл сохранен: ', $id > 0 ? 'да' : 'нет', PHP_EOL;

    File::removeById($id);

    var_dump(\CFile::GetFileArray($id));
}
finally
{
    $controller->delete();
}
```

Код выведет:

```text
Файл сохранен: да
bool(false)
```

`CFile::GetFileArray` возвращает `false`, потому что записи с этим ID больше нет.

## Смотрите также

- [Удалить файл File::remove](remove.md)
- [Задать ID файла File::setId](set-id.md)
