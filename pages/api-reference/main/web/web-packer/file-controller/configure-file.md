---
title: Задать файл для сборки FileController::configureFile
description: Метод FileController::configureFile задает ID прошлой сборки, модуль, подкаталог и имя файла, в который сохранится пакет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FileController::configureFile` задает файл, в который сохранится пакет: ID прошлой сборки, модуль, подкаталог и имя.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\FileController`:

```php
public function configureFile(?int $id, string $moduleId, string $dir, string $name): static
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `int`<br>`null` | ID файла прошлой сборки. `null` — файла еще нет |
| moduleId\* | `string` | Модуль, к которому относится файл. Значение попадает в поле `MODULE_ID` записи `b_file` |
| dir\* | `string` | Подкаталог для файла. Применяется, когда портал сохраняет исходные имена файлов (опция `main.save_original_file_name`); иначе ядро создает случайный подкаталог внутри каталога модуля |
| name\* | `string` | Имя файла с расширением, например `demo_loader.js` |

## Возвращаемое значение

Текущий объект. Это позволяет собрать вызовы цепочкой.

## Особенности

- Метод только запоминает настройки файла. Запись в `b_file` и файл на диске появляются при вызове `build`.
- ID прошлой сборки нужен, чтобы `build` удалил прежний файл перед сохранением нового. Новый ID возвращает результат сборки — его сохраняют у себя и передают сюда при следующей сборке.
- Метод назначает свой внутренний файл [Output\File](../output/file/index.md) выводом сборки. Объект, переданный в `setOutput`, после вызова заменяется.
- Тип файла вывод определяет по расширению имени.

## Примеры

**Пример.** Код собирает файл, передает его ID в новую сборку и выводит результат обеих проверок:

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

try
{
    $fileId = $controller->build()->getId();

    // ID сохраняют и передают при следующей сборке
    $next = (new FileController())
        ->configureFile($fileId, 'main', 'demo_webpacker', 'demo_loader.js');

    echo $fileId ? 'Сборка сохранена' : 'Сборка не сохранена';
    echo PHP_EOL;
    echo $next instanceof FileController ? 'Файл задан' : 'Файл не задан';
}
finally
{
    $controller->delete();
}
```

Код выведет:

```text
Сборка сохранена
Файл задан
```

## Смотрите также

- [FileController::delete](delete.md)
- [FileController::getLoader](get-loader.md)
