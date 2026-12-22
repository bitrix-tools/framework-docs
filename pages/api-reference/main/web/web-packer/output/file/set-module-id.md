---
title: Задать модуль файла File::setModuleId
description: Метод Output\File::setModuleId задает модуль, к которому относится файл сборки; без модуля сохранение файла невозможно.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::setModuleId` задает модуль файла: значение попадает в поле `MODULE_ID` записи `b_file` и в каталог загрузки.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Output\File`:

```php
public function setModuleId($moduleId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| moduleId\* | `string` | Код модуля, например `main` |

## Возвращаемое значение

Текущий объект. Это позволяет собрать вызовы цепочкой.

## Особенности

- Без модуля сохранение файла бросает `SystemException` с текстом `Module ID is empty.`.
- Код модуля задает [FileController::configureFile](../../file-controller/configure-file.md), когда вывод создает контроллер. Свой объект вывода настраивают этим методом.
- Файл сохраняется в каталог модуля внутри каталога загрузки портала.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `SystemException` | Модуль не задан и вызван метод сохранения файла |

## Примеры

**Пример.** Код сохраняет файл без модуля, получает ошибку, затем задает модуль и сохраняет снова:

```php
<?php
use Bitrix\Main\Web\WebPacker\Builder;
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Output\File;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;
use Bitrix\Main\SystemException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$builder = (new Builder())->addModule(
    new Module(
        'demo.module',
        (new Package())->addAsset((new JsAsset())->setContent("console.log('demo');"))
    )
);

$file = (new File())->setName('demo_module.js');

try
{
    try
    {
        $file->output($builder);
    }
    catch (SystemException $exception)
    {
        echo $exception->getMessage(), PHP_EOL;
    }

    $file->setModuleId('main');
    $result = $file->output($builder);

    echo 'Сборка сохранена: ', $result->isSuccess() ? 'да' : 'нет', PHP_EOL;
    echo 'Модуль в записи: ', \CFile::GetFileArray($result->getId())['MODULE_ID'], PHP_EOL;
}
finally
{
    $file->remove();
}
```

Код выведет:

```text
Module ID is empty.
Сборка сохранена: да
Модуль в записи: main
```

## Смотрите также

- [Задать имя файла File::setName](set-name.md)
- [FileController::configureFile](../../file-controller/configure-file.md)
