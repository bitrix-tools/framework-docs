---
title: Получить тип просмотрщика ItemAttributes::getViewerType
description: Метод ItemAttributes::getViewerType возвращает тип просмотрщика, который класс выбрал по MIME-типу и имени файла.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::getViewerType` возвращает тип, с которым просмотрщик откроет файл. По этому типу шаблон может заранее выбрать вид элемента, например вывести миниатюру для `image` и значок для остальных типов.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function getViewerType()
```

## Возвращаемое значение

Метод возвращает код типа строкой, например `image`, `video`, `audio`, `document`, `code` или `unknown`. Модули могут добавить свои типы. Полный порядок выбора — в разделе [Как класс выбирает тип](index.md#types) на странице класса.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\SystemException` | Код удалил атрибут `data-viewer-type`, и метод выбирает тип заново, а обработчик события [onPreviewRendererBuildList](../renderer/renderer/index.md#register) или [onTransformationBuildList](../transformation/transformation/index.md#register) вернул неверный список классов |

## Особенности

Если код удалил атрибут `data-viewer-type` методом [unsetAttribute](unset-attribute.md), метод снова определяет тип по данным файла и записывает его в атрибут.

## Примеры

**Пример.** Код определяет тип для трех файлов. У последнего файла неизвестный MIME-тип, и класс выбирает тип по расширению имени:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$files = [
    ['ID' => 15, 'CONTENT_TYPE' => 'image/png', 'ORIGINAL_NAME' => 'scheme.png'],
    ['ID' => 16, 'CONTENT_TYPE' => 'text/plain', 'ORIGINAL_NAME' => 'big.txt', 'FILE_SIZE' => 3000000],
    ['ID' => 17, 'CONTENT_TYPE' => 'application/x-demo', 'ORIGINAL_NAME' => 'contract.pdf'],
];

foreach ($files as $file)
{
    echo ItemAttributes::buildByFileData($file, '/files/' . $file['ID'] . '/')->getViewerType() . ' ';
}
```

Код выведет `image unknown document`. Второй файл больше 2 Мб, поэтому просмотрщик не покажет его текст.

## Смотрите также

- [ItemAttributes::setViewerType](set-viewer-type.md)
- [ItemAttributes::buildByFileData](build-by-file-data.md)
- [Просмотр файлов ui.viewer](../../../../../ui/ui-viewer.md)
