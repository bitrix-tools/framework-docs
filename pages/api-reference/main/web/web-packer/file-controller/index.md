---
title: FileController — сборка пакета в файл
description: Класс Bitrix\Main\Web\WebPacker\FileController собирает ресурсы модулей в JS-файл, сохраняет его в b_file и выдает код загрузчика для страницы.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web\WebPacker`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `FileController` собирает ресурсы модулей в один JS-файл, сохраняет его в `b_file` и выдает код загрузчика для страницы. Модули добавляют методом `addModule` — это объекты [Module](../module/index.md) с пакетами ресурсов [Package](../resource/package/index.md).

Класс наследует [Builder](../builder/index.md). Отличие в выводе: `Builder` возвращает строку, а `FileController` пишет файл и работает с его ID.

Сценарий сборки:

1. [configureFile](configure-file.md) — задать файл: ID прошлой сборки, модуль, подкаталог и имя.
2. `addModule` — добавить модули.
3. `build` — собрать и сохранить файл.
4. [getLoader](get-loader.md) и `getString` — получить тег `<script>` для страницы.

Новый ID файла нужно сохранить у себя и передать в [configureFile](configure-file.md) при следующей сборке. При удалении сборки вызывают [delete](delete.md).

Так работают модули ядра: класс `crm/lib/ui/webpack/base.php` и класс `landing/lib/assets/webpackfile.php`.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [delete](delete.md) | Удаляет файл прошлой сборки | |
| [configureFile](configure-file.md) | Задает файл для сборки | |
| [getLoader](get-loader.md) | Возвращает загрузчик файла | |

## Реализация методов базового класса {#implemented-methods}

| Метод | Особенность реализации |
| --- | --- |
| [Builder::setOutput](../builder/set-output.md) | Принимает только [Output\File](../output/file/index.md). Для другого объекта бросает `\Bitrix\Main\ArgumentException` с сообщением `Output File expected.` |
| [Builder::getOutput](../builder/get-output.md) | Без заданного вывода создает `Output\File` |

[delete](delete.md), [configureFile](configure-file.md) и [getLoader](get-loader.md) работают со своим внутренним файлом `Output\File` и каждый раз назначают его выводом. Объект, переданный в `setOutput`, после любого из этих методов заменяется.

## Унаследованные методы {#inherited-methods}

Методы [Builder](../builder/index.md) работают так же, как в базовом классе.

| Метод | Что делает |
| --- | --- |
| [build](../builder/build.md) | Собирает пакет и сохраняет файл. Сначала удаляет прежний файл по ID, затем сохраняет новый через `CFile::SaveFile` |
| [addModule](../builder/add-module.md) | Добавляет модуль в сборку |
| [addExtension](../builder/add-extension.md) | Добавляет расширение и его зависимости, сборка превращает их в модули |
| [hasCoreExtension](../builder/has-core-extension.md) | Проверяет, добавлено ли расширение `ui.webpacker` |
| [useMinification](../builder/use-minification.md) | Задает признак минификации. На сборку признак не влияет |
| [getModules](../builder/get-modules.md) | Возвращает модули сборки |
| [getModule](../builder/get-module.md) | Возвращает модуль по имени |
| [stringify](../builder/stringify.md) | Возвращает содержимое пакета строкой |
| [getDefaultSiteUri](../builder/get-default-site-uri.md) | Статический метод, возвращает адрес сайта для адресов файлов |

## Результат сборки {#build-result}

`build` возвращает объект [Output\Result](../output/result/index.md) — наследник `\Bitrix\Main\Result`.

| Метод | Что возвращает |
| --- | --- |
| `getId` | ID нового файла в `b_file` |
| `getContent` | Собранное содержимое файла |
| `isSuccess` | `true`, если файл сохранился |
| `getErrors` | Ошибки. Если файл не сохранился, среди них есть ошибка `Empty file ID.` |

Без модуля или имени файла сборка бросает `\Bitrix\Main\SystemException` с сообщением `Module ID is empty.` или `File name is empty.`.

## Примеры

**Пример.** Код собирает файл модуля `main`, выводит, сохранился ли он и получен ли адрес файла, затем удаляет файл:

```php
<?php
use Bitrix\Main\Web\WebPacker\FileController;
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$package = (new Package())
    ->addAsset((new JsAsset())->setContent("console.log('demo');"));

$controller = (new FileController())
    ->configureFile(null, 'main', 'demo_webpacker', 'demo_loader.js')
    ->addModule(new Module('demo.module', $package));

try
{
    $result = $controller->build();

    echo $result->isSuccess() ? 'Файл сохранен' : 'Файл не сохранен';
    echo PHP_EOL;

    $url = $controller->getLoader()->getFileUrl();
    echo $url !== '' ? 'Адрес получен' : 'Адреса нет';
}
finally
{
    $controller->delete();
}
```

Код выведет:

```text
Файл сохранен
Адрес получен
```

ID файла и адрес зависят от установки. Их возвращают `getId` и `getFileUrl`.

## Смотрите также

- [Module — модуль JS-пакета WebPacker](../module/index.md)
- [Package — набор ресурсов модуля](../resource/package/index.md)
- [FileController::getLoader](get-loader.md)
