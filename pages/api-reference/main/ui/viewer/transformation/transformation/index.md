---
title: Transformation — основа преобразования файлов для просмотрщика
description: 'Абстрактный класс Bitrix\Main\UI\Viewer\Transformation\Transformation описывает, какие файлы и в какой формат преобразовать для просмотрщика ui.viewer. Чтобы подключить свое правило, используйте событие onTransformationBuildList.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UI\Viewer\Transformation`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Transformation` — основа правил преобразования файлов. Правило задает MIME-типы исходных файлов, формат результата и предельный размер. По этим правилам просмотрщик `ui.viewer` показывает файлы, которые браузер не открывает сам, например документ DOCX в виде PDF.

Наследуйте класс, если просмотрщик должен преобразовывать файлы, которых нет в списках готовых классов. Если браузер может показать файл без преобразования, наследуйте класс [Renderer](../../renderer/renderer/index.md).

Сам класс не преобразует файлы. Это делает модуль `transformer`, который отправляет файл на сервер преобразования. Без модуля просмотрщик показывает заглушку с кнопкой скачивания.

Код приложения обычно не вызывает методы класса. Их вызывают классы ядра:

- `Bitrix\Main\UI\Viewer\Transformation\TransformerManager` — когда выбирает правило и отправляет файл на преобразование,
- [ItemAttributes](../../item-attributes/index.md) — когда определяет, каким типом просмотрщика открыть файл.

Подробнее о преобразовании файлов — в статье [Просмотр файлов ui.viewer](../../../../../../ui/ui-viewer.md).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getInputContentTypes](get-input-content-types.md) | Возвращает MIME-типы файлов, которые нужно преобразовать | |
| [getOutputContentType](get-output-content-type.md) | Возвращает MIME-тип результата | |
| [getOutputExtension](get-output-extension.md) | Возвращает расширение результата | |
| [buildTransformer](build-transformer.md) | Создает объект модуля `transformer`, который отправит файл на преобразование | |
| [getInputMaxSize](get-input-max-size.md) | Возвращает предельный размер исходного файла в байтах | |

## Готовые классы {#implementations}

Оба класса находятся в пространстве имен `Bitrix\Main\UI\Viewer\Transformation`.

| Класс | Что преобразует | Результат | Предельный размер по умолчанию |
| --- | --- | --- | --- |
| `Document` | Документы, таблицы, презентации, HTML и другие текстовые форматы | PDF | 10 Мб, в Битрикс24 — 40 Мб |
| `Video` | Видео AVI, MP4, M4V, H.264, WebM, OGG, 3GP, QuickTime, FLV, Matroska, WMV | MP4 | 300 Мб, на платных тарифах облачного Битрикс24 — 3072 Мб |

## Как ядро преобразует файл {#process}

Просмотрщик запрашивает файл, а ядро ищет для него отрисовщик — наследник [Renderer](../../renderer/renderer/index.md). Если отрисовщика и готовой копии нет, метод `TransformerManager::transform` отправляет файл на преобразование:

1. Подключает модуль `transformer` и читает данные файла.
2. Находит правило по MIME-типу файла. Если правила нет, ищет по MIME-типу, который соответствует расширению имени.
3. Сравнивает размер файла с результатом метода [getInputMaxSize](get-input-max-size.md).
4. Получает объект модуля `transformer` методом [buildTransformer](build-transformer.md).
5. Ставит файл в очередь на преобразование в формат из метода [getOutputExtension](get-output-extension.md).

Если один из первых четырех шагов не удался, метод возвращает объект [Result](../../../../result/index.md) с ошибкой и не отправляет файл.

Когда сервер вернет результат, ядро сохранит копию и запишет ее в таблицу [FilePreviewTable](../../file-preview-table/index.md). После этого просмотрщик покажет копию вместо исходного файла.

Просмотрщик отправляет на преобразование и видео, которое браузер не смог воспроизвести, даже если для него есть отрисовщик.

## Что реализует наследник {#extend}

| Метод | Нужно ли переопределять | Если не переопределить |
| --- | --- | --- |
| [getOutputContentType](get-output-content-type.md), [getOutputExtension](get-output-extension.md), [buildTransformer](build-transformer.md) | Обязательно, методы абстрактные | PHP остановит скрипт с ошибкой, когда загрузит класс |
| [getInputContentTypes](get-input-content-types.md) | Да, чтобы ядро нашло правило | Метод возвращает пустой массив, и ядро не выбирает правило |
| [getInputMaxSize](get-input-max-size.md) | Если большие файлы преобразовывать не нужно | Метод возвращает `0` — правило не ограничивает размер |

Ядро создает объект правила без аргументов. Если наследник объявляет конструктор, все его параметры должны быть необязательными.

Если нужно только расширить список документов, наследуйте готовый класс `Document` и переопределите `getInputContentTypes`. Сервер преобразования должен уметь открывать новый формат.

### Как подключить правило {#register}

1. Добавьте обработчик события `onTransformationBuildList` модуля `main`. Например, вызовите метод [addEventHandler](../../../../event-manager/add-event-handler.md) в файле `init.php` или зарегистрируйте обработчик при установке модуля.
2. Верните из обработчика объект [EventResult](../../../../event-result/index.md) с типом `EventResult::SUCCESS` и массивом имен классов.
3. Проверьте, что для MIME-типа результата есть отрисовщик. Для `application/pdf` и `video/mp4` в ядре есть готовые отрисовщики.

Ядро проверяет готовые классы раньше ваших, поэтому ваше правило не заменит `Document` или `Video` для MIME-типов из их списков.

{% note warning "" %}

Добавляйте обработчик до первого обращения к просмотрщику. Ядро собирает список правил один раз и хранит его до конца работы скрипта, поэтому не вызовет обработчик, который код добавил позже.

{% endnote %}

{% note warning "" %}

Ошибка в обработчике останавливает просмотр файлов. Если обработчик вернул не массив, имя несуществующего класса или класс, который не наследует `Transformation`, ядро выбрасывает исключение `\Bitrix\Main\SystemException`. Если установлен модуль `transformer`, исключение останавливает и отдачу файлов методом `CFile::ViewByUser`.

{% endnote %}

Ядро учитывает только результаты с типом `EventResult::SUCCESS`.

## Примеры

**Пример.** Правило `DemoNoteTransformation` преобразует файлы `application/x-demo-note` в PDF. Код подключает правило на время работы скрипта и проверяет, какое правило ядро выберет для двух файлов. Код не отправляет файлы на преобразование. Блок `finally` удаляет обработчик:

```php
<?php
use Bitrix\Main\EventManager;
use Bitrix\Main\EventResult;
use Bitrix\Main\UI\Viewer\Transformation\Transformation;
use Bitrix\Main\UI\Viewer\Transformation\TransformerManager;
use Bitrix\Transformer\DocumentTransformer;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoNoteTransformation extends Transformation
{
    public static function getInputContentTypes()
    {
        return ['application/x-demo-note'];
    }

    public function getOutputContentType()
    {
        return 'application/pdf';
    }

    public function getOutputExtension()
    {
        return 'pdf';
    }

    public function buildTransformer()
    {
        return new DocumentTransformer();
    }

    public function getInputMaxSize()
    {
        return 5 * 1024 * 1024;
    }
}

$eventManager = EventManager::getInstance();
$handlerKey = $eventManager->addEventHandler(
    'main',
    'onTransformationBuildList',
    static fn() => new EventResult(EventResult::SUCCESS, [DemoNoteTransformation::class])
);

try
{
    $manager = new TransformerManager();

    // На сайте возьмите данные файла методом CFile::GetFileArray
    $files = [
        ['CONTENT_TYPE' => 'application/x-demo-note', 'ORIGINAL_NAME' => 'units.demonote'],
        ['CONTENT_TYPE' => 'application/octet-stream', 'ORIGINAL_NAME' => 'units.docx'],
    ];

    foreach ($files as $file)
    {
        $transformation = $manager->buildTransformationByFile($file);

        echo get_class($transformation) . ' — ' . $transformation->getOutputExtension() . "\n";
    }
}
finally
{
    $eventManager->removeEventHandler('main', 'onTransformationBuildList', $handlerKey);
}
```

Код выведет:

```text
DemoNoteTransformation — pdf
Bitrix\Main\UI\Viewer\Transformation\Document — pdf
```

MIME-тип второго файла не подошел ни одному правилу, поэтому ядро нашло правило по расширению `docx`.

## Смотрите также

- [Renderer](../../renderer/renderer/index.md)
- [FilePreviewTable](../../file-preview-table/index.md)
- [Просмотр файлов ui.viewer](../../../../../../ui/ui-viewer.md)
- [События](../../../../../../framework/events.md)
