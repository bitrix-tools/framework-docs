---
title: Задать ширину видео ItemAttributes::setWidth
description: Метод ItemAttributes::setWidth задает атрибут data-viewer-width — предельную ширину видео в окне просмотра.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::setWidth` задает атрибут `data-viewer-width` — ширину, которую просмотрщик передает видеоплееру. Метод работает только вместе с [setHeight](set-height.md) и [setSources](set-sources.md). Если не задать высоту или источники, просмотрщик не прочитает ширину.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function setWidth(int $width): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| width\* | `int` | Задает ширину в пикселях |

## Возвращаемое значение

Метод возвращает текущий объект. Вызовы можно объединять в цепочку.

## Особенности

- Ширина и высота задают рамку, а не точный размер видео. Если видео больше рамки, просмотрщик уменьшает его с сохранением пропорций. Если видео меньше рамки, просмотрщик не растягивает его.
- Ширина окна с видео — не меньше 400 пикселей.
- Только просмотрщик видео читает атрибут `data-viewer-width`. Для изображений и документов атрибут не действует.
- Метод не проверяет, что ширина больше нуля.
- Чтобы удалить ширину, вызовите `unsetAttribute('data-viewer-width')`. Отдельного метода для этого нет.

## Примеры

**Пример.** Код готовит видео шириной 1280 и высотой 720 пикселей:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = [
    'ID' => 15,
    'CONTENT_TYPE' => 'video/mp4',
    'ORIGINAL_NAME' => 'assembly.mp4',
];

$attributes =
    ItemAttributes::buildByFileData($file, '/files/15/')
        ->setSources([['src' => '/files/15/', 'type' => 'video/mp4']])
        ->setWidth(1280)
        ->setHeight(720)
;

$data = $attributes->toDataSet();
echo $data['viewerWidth'] . ' x ' . $data['viewerHeight'];
```

Код выведет `1280 x 720`.

## Смотрите также

- [ItemAttributes::getWidth](get-width.md)
- [ItemAttributes::setHeight](set-height.md)
- [ItemAttributes::setSources](set-sources.md)
