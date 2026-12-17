---
title: Info — сведения о файле изображения
description: Класс Bitrix\Main\File\Image\Info хранит ширину, высоту, формат и MIME-тип файла изображения и дает готовые атрибуты для тега img.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\File\Image`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Объект `Info` описывает файл изображения: ширину, высоту, формат и MIME-тип. Его возвращает метод [Image::getInfo](../get-info.md), который читает заголовок файла: загружать изображение в память для этого не нужно.

Объект удобен, когда нужны только размеры — например, чтобы записать атрибуты `width` и `height` в тег `img` или заранее рассчитать рамку превью. Если нужна сама обработка картинки, работает класс [Image](../index.md).

Поля объекта заполняет движок из функции `getimagesize`: формат приходит оттуда числом, совпадающим с константами `IMAGETYPE_*`, а MIME-тип — строкой.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getWidth](get-width.md) | Возвращает ширину | |
| [setWidth](set-width.md) | Записывает ширину | |
| [getHeight](get-height.md) | Возвращает высоту | |
| [setHeight](set-height.md) | Записывает высоту | |
| [getFormat](get-format.md) | Возвращает формат | |
| [setFormat](set-format.md) | Записывает формат | |
| [getMime](get-mime.md) | Возвращает MIME-тип | |
| [setMime](set-mime.md) | Записывает MIME-тип | |
| [getAttributes](get-attributes.md) | Возвращает атрибуты `width` и `height` для тега `img` | |
| [swapSides](swap-sides.md) | Меняет ширину и высоту местами | |
| [isSupported](is-supported.md) | Проверяет, поддерживается ли формат движком | |
| [toRectangle](to-rectangle.md) | Возвращает размеры объектом Rectangle | |

## Смотрите также

- [Image](../index.md)
- [Image::getInfo](../get-info.md)
- [Rectangle](../rectangle/index.md)
