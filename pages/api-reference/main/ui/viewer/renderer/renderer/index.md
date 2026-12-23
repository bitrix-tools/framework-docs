---
title: Renderer — основа отрисовщика файлов для просмотрщика
description: 'Абстрактный класс Bitrix\Main\UI\Viewer\Renderer\Renderer описывает отрисовщик файла в просмотрщике ui.viewer. Чтобы подключить свой отрисовщик, используйте событие onPreviewRendererBuildList.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UI\Viewer\Renderer`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Renderer` — основа отрисовщиков файлов. Отрисовщик определяет, какие файлы он обслуживает, какой JS-класс их покажет и какие данные получит браузер. По этим сведениям просмотрщик `ui.viewer` открывает файл поверх страницы.

Наследуйте класс, если готовые отрисовщики не открывают нужный формат или файл нужно показать по-своему.

Код приложения обычно не вызывает методы отрисовщика. Их вызывают два класса ядра:

- [ItemAttributes](../../item-attributes/index.md) — когда готовит атрибуты файла для шаблона. Класс получает код типа и предельный размер файла и не создает объект отрисовщика.
- `Bitrix\Main\UI\Viewer\PreviewManager` — когда просмотрщик запрашивает данные файла. Класс создает объект отрисовщика и отправляет в браузер разметку и данные.

Как подготовить файл к просмотру — в статье [Просмотр файлов ui.viewer](../../../../../../ui/ui-viewer.md).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getAllowedContentTypes](get-allowed-content-types.md) | Возвращает MIME-типы файлов, которые обслуживает отрисовщик | |
| [getJsType](get-js-type.md) | Возвращает код типа, по которому просмотрщик выбирает JS-класс | |
| [getSizeRestriction](get-size-restriction.md) | Возвращает предельный размер файла в байтах | |
| [render](render.md) | Возвращает разметку файла | |
| [getData](get-data.md) | Возвращает данные для JS-класса | |
| [getOption](get-option.md) | Возвращает значение параметра отрисовщика | |

Методы `getAllowedContentTypes`, `getJsType` и `getSizeRestriction` статические. Ядро вызывает их без создания объекта.

## Константы {#constants}

| Константа | Значение | Описание |
| --- | --- | --- |
| `JS_TYPE_UNKNOWN` | `unknown` | Код типа для файлов, которые просмотрщик не открывает. Для них просмотрщик показывает заглушку с кнопкой скачивания |

## Готовые отрисовщики {#implementations}

Модуль `main` объявляет отрисовщики в пространстве имен `Bitrix\Main\UI\Viewer\Renderer`.

| Класс | Код типа | Какие файлы обслуживает | Предельный размер |
| --- | --- | --- | --- |
| `Pdf` | `document` | PDF | Нет |
| `Video` | `video` | Видео MP4, WebM, OGG, QuickTime, FLV | Нет |
| `Audio` | `audio` | Аудио MP3, OGG, MP4, WAV | Нет |
| `Image` | `image` | Изображения GIF, JPEG, PNG, WebP, BMP | Нет |
| `Markdown` | `markdown` | Файлы `text/markdown`, если модуль `ui` поддерживает этот тип | 2 Мб |
| `Code` | `code` | Текст и код | 2 Мб |
| `Stub` | `unknown` | Файлы, для которых нет другого отрисовщика | Нет |
| `RestrictedBySize` | `unknown` | Файлы, размер которых больше предельного | Нет |

Модуль Диск объявляет свои отрисовщики в пространстве имен `Bitrix\Disk\UI\Viewer\Renderer`. Из них Диск подключает к просмотрщику два:

- `Board` с кодом типа `board` — для досок,
- `Markdown` с кодом типа `markdown` — для файлов `text/markdown`, если сайт может обработать разметку.

## Как ядро выбирает отрисовщик {#selection}

Класс `PreviewManager` сначала проверяет отрисовщики из обработчиков события, затем встроенные. Класс выбирает отрисовщик по порядку:

1. Ищет по MIME-типу файла. Подходит первый отрисовщик, в списке которого есть этот тип.
2. Если первый поиск ничего не дал, ищет по MIME-типу, который соответствует расширению имени файла.
3. Если второй поиск тоже ничего не дал, берет `Stub`.

Если ядро выбрало `Stub`, оно проверяет, можно ли преобразовать файл в другой формат. Наследники класса [Transformation](../../transformation/transformation/index.md) задают правила преобразования.

{% note warning "" %}

Свой отрисовщик заменяет встроенный для всех файлов с тем же MIME-типом на всем сайте. Например, если указать `text/html`, отрисовщик `Code` перестанет обслуживать файлы HTML.

{% endnote %}

## Что реализует наследник {#extend}

| Метод | Нужно ли переопределять | Если не переопределить |
| --- | --- | --- |
| [render](render.md) | Обязательно, метод абстрактный | PHP остановит скрипт с ошибкой, когда загрузит класс |
| [getAllowedContentTypes](get-allowed-content-types.md) | Да, чтобы ядро нашло отрисовщик | Метод возвращает пустой массив, и ядро не выбирает отрисовщик |
| [getJsType](get-js-type.md) | Да, чтобы просмотрщик открыл файл | Метод возвращает `unknown`, и просмотрщик показывает заглушку |
| [getData](get-data.md) | Если JS-классу нужны данные от сервера | Метод возвращает `null` |
| [getSizeRestriction](get-size-restriction.md) | Если большие файлы открывать не нужно | Метод возвращает `null` — ограничения нет |

### Что доступно внутри класса {#properties}

Ядро создает объект отрисовщика с тремя аргументами. Сигнатура конструктора:

```php
public function __construct($name, Uri $sourceUri, array $options = [])
```

Конструктор сохраняет аргументы в защищенных свойствах:

- `name` — исходное имя файла,
- `sourceUri` — адрес файла, объект [Uri](../../../../web/uri/index.md),
- `options` — параметры отрисовщика. Читайте их методом [getOption](get-option.md).

Если наследник объявляет свой конструктор, этот конструктор должен принимать те же аргументы в том же порядке и передавать их в `parent::__construct`. Без этого свойства останутся пустыми, а метод `getOption` выбросит исключение `\Bitrix\Main\ArgumentException`.

{% note warning "" %}

Пользователь, который загрузил файл, задает его имя, а адрес приходит в запросе браузера. Экранируйте оба значения функцией `htmlspecialcharsbx`, когда выводите их в разметку. Не отправляйте с сервера запросы по адресу из `sourceUri`.

{% endnote %}

### Как подключить отрисовщик {#register}

1. Добавьте обработчик события `onPreviewRendererBuildList` модуля `main`. Например, вызовите метод [addEventHandler](../../../../event-manager/add-event-handler.md) в файле `init.php` или зарегистрируйте обработчик при установке модуля.
2. Верните из обработчика объект [EventResult](../../../../event-result/index.md) с типом `EventResult::SUCCESS` и массивом имен классов.
3. Свяжите код типа с JS-классом. Как это сделать — в разделе [Добавить свой тип файла](../../../../../../ui/ui-viewer.md#custom-file-type).

Третий шаг не нужен, если отрисовщик возвращает код встроенного типа, например `code`. В этом случае готовый JS-класс открывает файл.

{% note warning "" %}

Ошибка в обработчике затрагивает весь сайт. Она останавливает отдачу файлов методом `CFile::ViewByUser` и страницы, которые готовят атрибуты классом `ItemAttributes`. Метод `CFile::ViewByUser` при каждом вызове собирает список отрисовщиков. Если обработчик вернул не массив, имя несуществующего класса или класс, который не наследует `Renderer`, ядро выбрасывает исключение `\Bitrix\Main\SystemException`. До подключения обработчика проверьте, что автозагрузка находит класс.

{% endnote %}

Ядро учитывает только результаты с типом `EventResult::SUCCESS`.

## Примеры

**Пример.** Отрисовщик `DemoDiagramRenderer` обслуживает файлы диаграмм с MIME-типом `application/x-demo-diagram`. Код подключает отрисовщик на время работы скрипта и получает тип просмотрщика для двух файлов. Второй файл больше предельного размера. Блок `finally` удаляет обработчик:

```php
<?php
use Bitrix\Main\EventManager;
use Bitrix\Main\EventResult;
use Bitrix\Main\UI\Viewer\ItemAttributes;
use Bitrix\Main\UI\Viewer\Renderer\Renderer;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoDiagramRenderer extends Renderer
{
    public static function getAllowedContentTypes()
    {
        return ['application/x-demo-diagram'];
    }

    public static function getJsType()
    {
        return 'demo-diagram';
    }

    public static function getSizeRestriction()
    {
        return 1024 * 1024;
    }

    public function render()
    {
        return null;
    }

    public function getData()
    {
        return ['src' => $this->sourceUri];
    }
}

$eventManager = EventManager::getInstance();
$handlerKey = $eventManager->addEventHandler(
    'main',
    'onPreviewRendererBuildList',
    static fn() => new EventResult(EventResult::SUCCESS, [DemoDiagramRenderer::class])
);

try
{
    foreach ([2048, 2097152] as $size)
    {
        // На сайте возьмите данные файла методом CFile::GetFileArray
        $attributes = ItemAttributes::buildByFileData(
            [
                'ID' => 15,
                'CONTENT_TYPE' => 'application/x-demo-diagram',
                'ORIGINAL_NAME' => 'units.demodiagram',
                'FILE_SIZE' => $size,
            ],
            '/files/15/'
        );

        echo $size . ' — ' . $attributes->getViewerType() . "\n";
    }
}
finally
{
    $eventManager->removeEventHandler('main', 'onPreviewRendererBuildList', $handlerKey);
}
```

Код выведет:

```text
2048 — demo-diagram
2097152 — unknown
```

Чтобы файл открылся в браузере, свяжите код `demo-diagram` с JS-классом.

## Смотрите также

- [ItemAttributes](../../item-attributes/index.md)
- [Transformation](../../transformation/transformation/index.md)
- [Просмотр файлов ui.viewer](../../../../../../ui/ui-viewer.md)
- [События](../../../../../../framework/events.md)
