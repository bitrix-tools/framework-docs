---
title: ItemAttributes — атрибуты файла для просмотрщика
description: Класс Bitrix\Main\UI\Viewer\ItemAttributes готовит data-атрибуты, по которым расширение ui.viewer открывает файл поверх страницы.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UI\Viewer`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `ItemAttributes` собирает атрибуты `data-*` для тега, который представляет файл в шаблоне. По этим атрибутам JS-расширение `ui.viewer` модуля `ui` открывает файл поверх страницы по клику. Класс нужен для вложений, документов и галерей, когда пользователь должен посмотреть файл без скачивания.

Класс работает только с разметкой. Он не отдает файл и не проверяет права. Ваш обработчик отдает файл по адресу из `data-src` и проверяет доступ. Как подготовить обработчик — в разделе [Подготовить точку отдачи файла](../../../../../ui/ui-viewer.md#file-endpoint) статьи о просмотрщике.

Подробнее о работе просмотрщика — в статье [Просмотр файлов ui.viewer](../../../../../ui/ui-viewer.md).

## Как вывести файл в шаблоне {#template}

1. Подключите расширение методом [Extension::load](../../extension/load.md) — `Extension::load('ui.viewer')`.
2. Создайте объект по ID или данным файла и передайте адрес, по которому браузер получит файл.
3. Задайте заголовок. Если файлов несколько, объедините их в группу методом [setGroupBy](set-group-by.md).
4. Подставьте объект внутрь тега:

```php
<a href="#" <?= $attributes ?>><?= htmlspecialcharsbx($name) ?></a>
```

Метод `__toString` собирает строку атрибутов, поэтому объект можно выводить без вызова [toString](to-string.md). Тег может быть любым, например ссылкой, блоком или изображением. Если блок или изображение лежит внутри ссылки с `target="_blank"`, просмотрщик не откроет файл.

Если разметку создает JavaScript, передайте ему массив из метода [toDataSet](to-data-set.md) или [toVueBind](to-vue-bind.md).

### Что экранировать {#escaping}

| Данные | Кто экранирует |
| --- | --- |
| Значения атрибутов, источники и действия в строке для тега | Класс. Не экранируйте их заранее |
| Текст внутри тега и атрибуты, которые добавили в тег без класса | Автор шаблона функцией `htmlspecialcharsbx` |
| Имена атрибутов в [setAttribute](set-attribute.md) | Никто. Не берите имена из данных пользователя |
| Значения в массивах `toDataSet` и `toVueBind` | Автор кода, если выводит их в HTML сам |

Методы [setTitle](set-title.md), [setGroupBy](set-group-by.md) и [setTypeClass](set-type-class.md) экранируют значение еще раз. Из-за этого `&` в заголовке превращается в видимый текст `&amp;`. Если в имени файла бывают символы `&`, `"`, `<` и `>`, задайте заголовок вызовом `setAttribute('data-title', $name)`.

## Как класс выбирает тип {#types}

Классы из пространства имен `Bitrix\Main\UI\Viewer\Renderer` определяют тип просмотрщика. Каждый класс объявляет свой список MIME-типов.

| Тип | Класс | Какие файлы |
| --- | --- | --- |
| `document` | `Pdf` | `application/pdf` |
| `video` | `Video` | `video/mp4`, `video/webm`, `video/ogg`, `video/quicktime`, `video/x-flv` |
| `audio` | `Audio` | `audio/mp3`, `audio/mpeg`, `audio/ogg`, `audio/mp4`, `audio/x-m4a`, `audio/wav`, `audio/x-wav` |
| `image` | `Image` | `image/jpeg`, `image/png`, `image/gif`, `image/webp`, `image/bmp` |
| `markdown` | `Markdown` | `text/markdown` размером до 2 Мб, если модуль `ui` поддерживает этот тип |
| `code` | `Code` | Текст и код размером до 2 Мб, например `text/plain`, `text/html`, `text/css`, `text/csv`, `application/json`, `application/xml`, `text/javascript`, `application/x-php`. Файлы `text/markdown` — если тип `markdown` недоступен |
| `unknown` | `Stub`, `RestrictedBySize` | Остальные файлы и текстовые файлы больше 2 Мб. Просмотрщик показывает заглушку с кнопкой скачивания |

Класс ищет тип по порядку:

1. По ключу `CONTENT_TYPE` из данных файла.
2. По расширению имени из ключа `ORIGINAL_NAME`, если первый поиск ничего не дал.
3. По результату конвертации, если установлен модуль `transformer`. Файл, который модуль преобразует в PDF, получает тип `document`, а видео для преобразования в MP4 — тип `video`.

Если ничего не подошло, файл получает тип `unknown`.

Модули добавляют свои типы через событие [onPreviewRendererBuildList](../renderer/renderer/index.md#register) модуля `main`. Класс проверяет эти типы раньше встроенных. Например, модуль Диск добавляет тип `board` для досок.

{% note warning "" %}

Файл с MIME-типом `application/octet-stream` может получить чужой тип. Класс запоминает тип просмотрщика для каждого MIME-типа до конца работы скрипта, хотя выбирает тип и по имени файла. Если первым был `contract.pdf`, все следующие файлы с `application/octet-stream` получат тип `document`, даже архивы. Если первым был архив, следующий `contract.pdf` получит тип `unknown`.

Для таких файлов уточните ключ `CONTENT_TYPE` методом [MimeType::getByFilename](../../../web/mime-type/get-by-filename.md) и создайте объект методом [buildByFileData](build-by-file-data.md). Если `getByFilename` тоже вернул `application/octet-stream`, файл получит запомненный тип. В этом случае задайте тип методом [setViewerType](set-viewer-type.md), например `unknown`.

{% endnote %}

## Методы класса

Методы делятся на группы по назначению.

### Создание

Конструктор класса закрыт. Объект создают статические методы.

| Метод | Описание | С версии |
| --- | --- | --- |
| [buildByFileId](build-by-file-id.md) | Создает атрибуты по ID файла. Если файла нет, выбрасывает исключение |  |
| [tryBuildByFileId](try-build-by-file-id.md) | Создает атрибуты по ID файла. Если файла нет, возвращает объект с типом `unknown` |  |
| [buildByFileData](build-by-file-data.md) | Создает атрибуты по массиву данных файла. Если `ID` нет или он пустой, выбрасывает исключение |  |
| [tryBuildByFileData](try-build-by-file-data.md) | Создает атрибуты по массиву данных файла. Если `ID` нет или он пустой, возвращает объект с типом `unknown` |  |
| [buildAsUnknownType](build-as-unknown-type.md) | Создает атрибуты только по адресу файла |  |

### Вывод

| Метод | Описание | С версии |
| --- | --- | --- |
| [toString](to-string.md) | Возвращает строку для HTML-тега |  |
| [toDataSet](to-data-set.md) | Возвращает массив для свойства `dataset` DOM-элемента |  |
| [toVueBind](to-vue-bind.md) | Возвращает массив с полными именами атрибутов для `v-bind` |  |

### Заголовок и группа

| Метод | Описание | С версии |
| --- | --- | --- |
| [setTitle](set-title.md) | Задает заголовок в шапке окна |  |
| [setGroupBy](set-group-by.md) | Объединяет файлы страницы в группу, чтобы листать их |  |
| [getGroupBy](get-group-by.md) | Возвращает идентификатор группы |  |
| [unsetGroupBy](unset-group-by.md) | Убирает файл из группы |  |

### Тип просмотрщика

| Метод | Описание | С версии |
| --- | --- | --- |
| [setViewerType](set-viewer-type.md) | Заменяет тип, который выбрал класс |  |
| [getViewerType](get-viewer-type.md) | Возвращает тип просмотрщика |  |
| [setTypeClass](set-type-class.md) | Задает JS-класс для своего типа файла |  |
| [getTypeClass](get-type-class.md) | Возвращает имя JS-класса |  |
| [setExtension](set-extension.md) | Задает JS-расширение, которое просмотрщик загружает перед показом |  |
| [getExtension](get-extension.md) | Возвращает имя JS-расширения |  |

### Видео

| Метод | Описание | С версии |
| --- | --- | --- |
| [setSources](set-sources.md) | Задает список источников видео |  |
| [getSources](get-sources.md) | Возвращает список источников |  |
| [clearSources](clear-sources.md) | Удаляет все источники |  |
| [setWidth](set-width.md) | Задает предельную ширину видео в окне |  |
| [getWidth](get-width.md) | Возвращает заданную ширину |  |
| [setHeight](set-height.md) | Задает предельную высоту видео в окне |  |
| [getHeight](get-height.md) | Возвращает заданную высоту |  |

### Действия

| Метод | Описание | С версии |
| --- | --- | --- |
| [addAction](add-action.md) | Добавляет действие в меню просмотрщика |  |
| [getActions](get-actions.md) | Возвращает список действий |  |
| [clearActions](clear-actions.md) | Удаляет все действия |  |

### Произвольные атрибуты

| Метод | Описание | С версии |
| --- | --- | --- |
| [setAttribute](set-attribute.md) | Задает любой атрибут тега |  |
| [getAttribute](get-attribute.md) | Возвращает значение одного атрибута |  |
| [getAttributes](get-attributes.md) | Возвращает все атрибуты без источников и действий |  |
| [issetAttribute](isset-attribute.md) | Проверяет, задан ли атрибут |  |
| [unsetAttribute](unset-attribute.md) | Удаляет атрибут |  |

## Наследование {#inheritance}

Класс можно наследовать, чтобы добавлять атрибуты ко всем файлам модуля. Статические методы создают объект того класса, у которого их вызвали. Например, модуль Диск использует наследника `Bitrix\Disk\Ui\FileAttributes`.

Наследник может переопределить защищенные методы:

- `setDefaultAttributes` — задает атрибуты при создании объекта,
- `getViewerTypeByFile` — выбирает тип по данным файла, метод статический.

В своем методе `setDefaultAttributes` вызовите родительский, иначе в объекте не будет атрибутов `data-viewer` и `data-src`.

## Примеры

**Пример.** Код сохраняет текстовый файл, выводит ссылку на него и удаляет файл в конце:

```php
<?php
use Bitrix\Main\Config\Option;
use Bitrix\Main\IO\Directory;
use Bitrix\Main\UI\Extension;
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$fileId = \CFile::SaveFile(
    [
        'name' => 'demo_api_readme.txt',
        'type' => 'text/plain',
        'content' => 'Assembly instructions',
        'MODULE_ID' => 'main',
    ],
    'demo_api'
);

try
{
    $file = \CFile::GetFileArray($fileId);
    $name = $file['ORIGINAL_NAME'];

    Extension::load('ui.viewer');

    $attributes = ItemAttributes::buildByFileData($file, '/local/show-file.php?fileId=' . $fileId);
    $attributes->setAttribute('data-title', $name);

    echo '<a href="#" ' . $attributes . '>' . htmlspecialcharsbx($name) . '</a>';
}
finally
{
    \CFile::Delete($fileId);

    $uploadDir = Option::get('main', 'upload_dir', 'upload');
    $directory = new Directory($_SERVER['DOCUMENT_ROOT'] . '/' . $uploadDir . '/demo_api');
    if ($directory->isExists() && count($directory->getChildren()) === 0)
    {
        $directory->delete();
    }
}
```

Код выведет ссылку, в которой `15` — ID файла:

```html
<a href="#" data-viewer="" data-viewer-type="code" data-src="/local/show-file.php?fileId=15" data-title="demo_api_readme.txt" >demo_api_readme.txt</a>
```

По клику просмотрщик запросит файл у обработчика `/local/show-file.php`. Создайте этот обработчик заранее.

## Смотрите также

- [Просмотр файлов ui.viewer](../../../../../ui/ui-viewer.md)
- [Extension::load](../../extension/load.md)
- [BFile](../../../engine/response/b-file/index.md)
- [MimeType](../../../web/mime-type/index.md)
