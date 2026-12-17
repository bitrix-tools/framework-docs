---
title: Рассчитать рамку Rectangle::resize
description: Метод Rectangle::resize рассчитывает рамку превью в режиме Image::RESIZE_*, меняя либо исходный, либо целевой прямоугольник.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод рассчитывает, как картинка впишется в нужную рамку или обрежется под нее. Результат расчета передают в [Image::resize](../resize.md), который перерисовывает пиксели.

Сигнатура метода в классе `Bitrix\Main\File\Image\Rectangle`:

```php
public function resize(Rectangle $destination, $mode)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| destination\* | `\Bitrix\Main\File\Image\Rectangle` | Прямоугольник рамки: желаемые ширина и высота результата |
| mode\* | `int` | Режим — одна из констант `Image::RESIZE_*` |

## Возвращаемое значение

Метод возвращает `true`, если изображение нужно перерисовать, и `false` в остальных случаях. Это не признак успеха: `false` означает, что картинка уже соответствует рамке или расчет невозможен.

## Особенности

Метод меняет переданные объекты, а не возвращает новые:

- `Image::RESIZE_PROPORTIONAL` и `Image::RESIZE_PROPORTIONAL_ALT` меняют прямоугольник назначения: он получает размеры результата, а исходный прямоугольник остается нетронутым;
- `Image::RESIZE_EXACT` меняет исходный прямоугольник: он получает область, которую нужно вырезать, а прямоугольник назначения остается нетронутым.

Нулевая сторона у любого из прямоугольников или совпадение размеров дают `false`, и объекты остаются без изменений.

В режимах с сохранением пропорций картинка не увеличивается: коэффициент ограничен единицей, поэтому `true` возвращается только при уменьшении. Разница между двумя такими режимами в том, что `RESIZE_PROPORTIONAL` сравнивает ширину с шириной и высоту с высотой, а `RESIZE_PROPORTIONAL_ALT` берет большую сторону исходника против ширины рамки и меньшую против высоты. Для горизонтальной картинки результат одинаковый, для вертикальной — разный.

Неизвестный режим возвращает `false`.

## Примеры

**Пример.** Картинка 800 на 600 вписывается в рамку 200 на 200:

```php
<?php
use Bitrix\Main\File\Image;
use Bitrix\Main\File\Image\Rectangle;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$source = new Rectangle(800, 600);
$destination = new Rectangle(200, 200);

var_dump($source->resize($destination, Image::RESIZE_PROPORTIONAL));
echo $destination->getWidth() . 'x' . $destination->getHeight();
echo PHP_EOL;

$source = new Rectangle(800, 600);
$destination = new Rectangle(800, 600);
var_dump($source->resize($destination, Image::RESIZE_PROPORTIONAL));
```

Код выведет `bool(true)`, `200x150` и `bool(false)`: размеры совпали, менять нечего.

## Смотрите также

- [Rectangle](index.md)
- [Image::resize](../resize.md)
