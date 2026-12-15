---
title: Задать высоту видео ItemAttributes::setHeight
description: Метод ItemAttributes::setHeight задает атрибут data-viewer-height — предельную высоту видео в окне просмотра.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::setHeight` задает атрибут `data-viewer-height` — высоту, которую просмотрщик передает видеоплееру. Метод [setWidth](set-width.md) задает вторую сторону. Просмотрщик учитывает размеры, только когда заданы обе стороны и список источников.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function setHeight(int $height): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| height\* | `int` | Задает высоту в пикселях |

## Возвращаемое значение

Метод возвращает текущий объект. Вызовы можно объединять в цепочку.

## Особенности

- Ширина и высота задают рамку, а не точный размер видео. Если видео больше рамки, просмотрщик уменьшает его с сохранением пропорций. Если видео меньше рамки, просмотрщик не растягивает его.
- Высота окна с видео — не меньше 130 пикселей. Если окно браузера низкое, просмотрщик уменьшает высоту рамки.
- Если источники не задали, просмотрщик получает размеры плеера в ответе сервера вместе с источниками.
- Чтобы удалить высоту, вызовите `unsetAttribute('data-viewer-height')`. После этого просмотрщик не учтет и ширину.

## Примеры

**Пример.** Код вычисляет высоту по ширине для видео с пропорциями 16:9:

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
        ->setWidth(960)
;
$attributes->setHeight(intdiv($attributes->getWidth() * 9, 16));

echo $attributes->getHeight();
```

Код выведет `540`.

## Смотрите также

- [ItemAttributes::getHeight](get-height.md)
- [ItemAttributes::setWidth](set-width.md)
- [ItemAttributes::setSources](set-sources.md)
