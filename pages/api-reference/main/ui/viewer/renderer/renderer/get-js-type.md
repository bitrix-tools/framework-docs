---
title: Получить код типа просмотрщика Renderer::getJsType
description: Метод Renderer::getJsType возвращает код типа, по которому расширение ui.viewer выбирает JS-класс для показа файла.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Renderer::getJsType` возвращает код типа просмотрщика. Код связывает отрисовщик на сервере с JS-классом, который показывает файл в браузере. Наследник переопределяет метод.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\Renderer\Renderer`:

```php
public static function getJsType()
```

## Возвращаемое значение

Метод возвращает строку с кодом типа. В базовом классе метод возвращает `unknown` — значение константы `Renderer::JS_TYPE_UNKNOWN`.

Встроенные отрисовщики возвращают коды `document`, `video`, `audio`, `image`, `markdown` и `code`. Код каждого класса — в разделе [Готовые отрисовщики](index.md#implementations).

## Когда ядро вызывает метод {#calls}

Класс [ItemAttributes](../../item-attributes/index.md) вызывает метод, когда определяет тип файла, и записывает код в атрибут `data-viewer-type`. По этому атрибуту расширение `ui.viewer` находит JS-класс.

## Как выбрать код {#choose}

- Чтобы открыть файл готовым JS-классом, верните код встроенного типа, например `code` для текста.
- Чтобы открыть файл своим JS-классом, верните новый код и свяжите его с этим классом функцией `BX.UI.Viewer.addType`. Подробнее — в разделе [Добавить свой тип файла](../../../../../../ui/ui-viewer.md#custom-file-type).

Не возвращайте `unknown`, если задаете JS-класс методом [setTypeClass](../../item-attributes/set-type-class.md). Для встроенных кодов расширение берет свой JS-класс, поэтому покажет заглушку, а не откроет файл вашим классом.

Если с кодом не связан JS-класс, расширение тоже показывает заглушку и пишет предупреждение в консоль браузера.

## Примеры

**Пример.** Отрисовщик `DemoDiagramRenderer` возвращает свой код типа. Скрипт выводит этот код, затем код класса `Pdf` и проверяет, что класс `Stub` возвращает `unknown`:

```php
<?php
use Bitrix\Main\UI\Viewer\Renderer\Pdf;
use Bitrix\Main\UI\Viewer\Renderer\Renderer;
use Bitrix\Main\UI\Viewer\Renderer\Stub;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoDiagramRenderer extends Renderer
{
    public static function getJsType()
    {
        return 'demo-diagram';
    }

    public function render()
    {
        return null;
    }
}

echo DemoDiagramRenderer::getJsType() . "\n";
echo Pdf::getJsType() . "\n";
var_dump(Stub::getJsType() === Renderer::JS_TYPE_UNKNOWN);
```

Код выведет:

```text
demo-diagram
document
bool(true)
```

## Смотрите также

- [ItemAttributes::getViewerType](../../item-attributes/get-viewer-type.md)
- [Renderer::getAllowedContentTypes](get-allowed-content-types.md)
