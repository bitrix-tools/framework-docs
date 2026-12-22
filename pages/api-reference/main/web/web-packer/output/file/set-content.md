---
title: Запомнить содержимое сборки File::setContent
description: 'Метод Output\File::setContent сохраняет значение в объекте, но на файл оно не влияет: сборка записывает результат Builder::stringify.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::setContent` запоминает строку содержимого в объекте вывода.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Output\File`:

```php
public function setContent($content)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| content\* | `string` | Строка содержимого |

## Возвращаемое значение

Текущий объект. Это позволяет собрать вызовы цепочкой.

## Особенности

- Значение нигде в классе не читается: геттера у него нет, а сохранение файла берет результат сборки. Поэтому на файл и на результат сборки метод не влияет.
- Содержимое сборки в файл пишет защищенный метод сохранения, а в результат — [Output\Result::setContent](../result/set-content.md).
- Задавать содержимое сборки через этот метод бесполезно: его формируют ресурсы модулей в [Builder](../../builder/index.md).

## Примеры

**Пример.** Код задает метку через `setContent`, собирает файл и проверяет, что в файле метки нет, а код модуля есть:

```php
<?php
use Bitrix\Main\Web\WebPacker\FileController;
use Bitrix\Main\Web\WebPacker\Module;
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
    $controller->getOutput()->setContent('MARKER_SET_CONTENT');
    $id = $controller->build()->getId();

    $record = \CFile::GetFileArray($id);
    $content = file_get_contents($_SERVER['DOCUMENT_ROOT'] . $record['SRC']);

    echo 'Метка из setContent в файле: ',
        str_contains($content, 'MARKER_SET_CONTENT') ? 'есть' : 'нет',
        PHP_EOL;
    echo 'Код модуля в файле: ',
        str_contains($content, "console.log('demo');") ? 'есть' : 'нет',
        PHP_EOL;
}
finally
{
    $controller->delete();
}
```

Код выведет:

```text
Метка из setContent в файле: нет
Код модуля в файле: есть
```

## Смотрите также

- [Задать ID файла File::setId](set-id.md)
- [Result — результат сборки WebPacker](../result/index.md)
