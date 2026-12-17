---
title: Mask — матрица свертки
description: Класс Bitrix\Main\File\Image\Mask хранит матрицу свертки 3 на 3 для метода Image::filter и умеет строить матрицу резкости.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\File\Image`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Объект `Mask` описывает матрицу свертки: как результат каждого пикселя зависит от его окружения. Матрицу передают в [Image::filter](../filter.md), который применяет ее к изображению.

Готовая матрица нужна для повышения резкости: ее строит метод [createSharpen](create-sharpen.md). Свою матрицу задают конструктором или через доступ к объекту как к массиву. Матрица по умолчанию состоит из девяти единиц, и фильтр с ней почти не меняет картинку.

Класс реализует `\ArrayAccess`, поэтому строки матрицы читают и записывают обращением `$mask[0]`, `$mask[] = ...`, проверяют через `isset` и удаляют через `unset`.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает матрицу, по умолчанию из единиц | |
| [getValue](get-value.md) | Возвращает матрицу строками | |
| [getVector](get-vector.md) | Возвращает матрицу одним массивом | |
| [createSharpen](create-sharpen.md) | Строит матрицу резкости | |
| [offsetSet](offset-set.md) | Записывает строку матрицы по индексу | |
| [offsetExists](offset-exists.md) | Проверяет, есть ли строка с таким индексом | |
| [offsetGet](offset-get.md) | Возвращает строку матрицы по индексу | |
| [offsetUnset](offset-unset.md) | Удаляет строку матрицы по индексу | |

## Как матрица попадает в движок

Движок на GD передает в `imageconvolution` матрицу из [getValue](get-value.md) целиком: девять чисел тремя строками.

Движок на Imagick работает по-разному в зависимости от версии ImageMagick и расширения imagick. На ImageMagick 7 и imagick 3.4.0 и новее матрица из [getValue](get-value.md) превращается в объект `ImagickKernel::fromMatrix`, на более старых версиях в `convolveImage` уходит плоский массив из [getVector](get-vector.md).

## Примеры

**Пример.** Матрица резкости применяется к картинке:

```php
<?php
use Bitrix\Main\File\Image;
use Bitrix\Main\File\Image\Mask;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.png';
$resource = imagecreatetruecolor(100, 100);
imagefilledrectangle($resource, 30, 30, 70, 70, imagecolorallocate($resource, 0, 0, 255));
imagepng($resource, $file);

$image = new Image($file);
$image->load();

var_dump($image->filter(Mask::createSharpen(15)));

$image->clear();
unlink($file);
```

Код выведет `bool(true)`.

## Смотрите также

- [Image::filter](../filter.md)
- [Mask::createSharpen](create-sharpen.md)
