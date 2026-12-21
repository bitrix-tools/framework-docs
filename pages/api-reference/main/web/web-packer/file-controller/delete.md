---
title: Удалить файл сборки FileController::delete
description: Метод FileController::delete удаляет файл прошлой сборки по его ID из b_file.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FileController::delete` удаляет файл прошлой сборки по его ID.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\FileController`:

```php
public function delete()
```

## Особенности

- Если ID файла не задан, метод ничего не делает и ошибку не бросает.
- Удаление выполняет `CFile::Delete`. Вместе с записью в `b_file` пропадает и сам файл в каталоге загрузки.
- Метод удаляет только файл. Модули, расширения и настройки файла в объекте остаются: следующая сборка сохранит новый файл с тем же модулем, подкаталогом и именем.
- ID, который вернула прошлая сборка, методу не передают. Его задают заранее методом [configureFile](configure-file.md).

## Примеры

**Пример.** Код собирает файл, проверяет запись в `b_file` до и после удаления:

```php
<?php
use Bitrix\Main\Web\WebPacker\FileController;
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$controller = (new FileController())
    ->configureFile(null, 'main', 'demo_webpacker', 'demo_loader.js')
    ->addModule(
        new Module(
            'demo.module',
            (new Package())->addAsset(
                (new JsAsset())->setContent("console.log('demo');")
            )
        )
    );

$result = $controller->build();
$fileId = $result->getId();

echo $fileId ? 'Файл создан' : 'Файл не создан';
echo PHP_EOL;

$controller->delete();

echo \CFile::GetByID($fileId)->Fetch() ? 'Файл остался' : 'Файл удален';
```

Код выведет:

```text
Файл создан
Файл удален
```

## Смотрите также

- [FileController::configureFile](configure-file.md)
- [FileController — сборка пакета в файл](index.md)
