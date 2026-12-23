---
title: Получить MIME-типы файлов Renderer::getAllowedContentTypes
description: Метод Renderer::getAllowedContentTypes возвращает MIME-типы файлов, которые обслуживает отрисовщик просмотрщика ui.viewer.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Renderer::getAllowedContentTypes` возвращает список MIME-типов. По этому списку ядро выбирает отрисовщик для файла. Наследник переопределяет метод.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\Renderer\Renderer`:

```php
public static function getAllowedContentTypes()
```

## Возвращаемое значение

Метод возвращает массив строк, например `['application/pdf']`. В базовом классе метод возвращает пустой массив. Если не переопределить метод, ядро не выбирает отрисовщик.

## Когда ядро вызывает метод {#calls}

Класс `Bitrix\Main\UI\Viewer\PreviewManager` вызывает метод у каждого отрисовщика по очереди, пока не найдет подходящий. Полный порядок — в разделе [Как ядро выбирает отрисовщик](index.md#selection).

## Особенности

- Ядро строго сравнивает MIME-тип файла со строками списка. При сохранении файла ядро приводит тип к нижнему регистру и убирает параметры, поэтому пишите `text/plain`, а не `text/plain; charset=utf-8`.
- Для некоторых расширений метод [MimeType::getByFilename](../../../../web/mime-type/get-by-filename.md) возвращает тип с заглавными буквами, например `application/vnd.ms-word.document.macroEnabled.12` для `docm`. Для таких форматов укажите в списке оба варианта — тип из `getByFilename` и тот же тип в нижнем регистре. Иначе ядро не найдет отрисовщик при поиске по расширению.
- Если MIME-тип файла не подошел ни одному отрисовщику, ядро определяет тип по расширению имени методом `MimeType::getByFilename` и повторяет поиск.
- Не добавляйте в список `application/octet-stream`. Метод `MimeType::getByFilename` возвращает этот тип для всех неизвестных расширений, поэтому отрисовщик получит и файлы других форматов.

## Примеры

**Пример.** Отрисовщик `DemoLogRenderer` наследует готовый класс `Code` и открывает файлы `application/x-demo-log` как текст. Код подключает отрисовщик на время работы скрипта и проверяет, какой класс выберет ядро. MIME-тип второго файла не подходит ни одному отрисовщику, поэтому ядро ищет по расширению `pdf`:

```php
<?php
use Bitrix\Main\EventManager;
use Bitrix\Main\EventResult;
use Bitrix\Main\UI\Viewer\PreviewManager;
use Bitrix\Main\UI\Viewer\Renderer\Code;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoLogRenderer extends Code
{
    public static function getAllowedContentTypes()
    {
        return ['application/x-demo-log'];
    }
}

$eventManager = EventManager::getInstance();
$handlerKey = $eventManager->addEventHandler(
    'main',
    'onPreviewRendererBuildList',
    static fn() => new EventResult(EventResult::SUCCESS, [DemoLogRenderer::class])
);

try
{
    $previewManager = new PreviewManager();

    echo $previewManager->getRenderClassByFile([
        'contentType' => 'application/x-demo-log',
        'originalName' => 'units.demolog',
    ]) . "\n";

    echo $previewManager->getRenderClassByFile([
        'contentType' => 'application/x-demo',
        'originalName' => 'units.pdf',
    ]) . "\n";
}
finally
{
    $eventManager->removeEventHandler('main', 'onPreviewRendererBuildList', $handlerKey);
}
```

Код выведет:

```text
DemoLogRenderer
Bitrix\Main\UI\Viewer\Renderer\Pdf
```

## Смотрите также

- [Renderer::getJsType](get-js-type.md)
- [Как подключить отрисовщик](index.md#register)
