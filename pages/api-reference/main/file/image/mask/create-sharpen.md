---
title: Построить матрицу резкости Mask::createSharpen
description: Метод Mask::createSharpen строит матрицу свертки для повышения резкости с заданной точностью.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод строит матрицу резкости. Ее применяют к изображению через [Image::filter](../filter.md) и так получают эффект повышения резкости.

Сигнатура метода в классе `Bitrix\Main\File\Image\Mask`:

```php
public static function createSharpen($precision)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| precision\* | `int` | Точность. Определяет коэффициент `k = 1 / precision` вокруг центрального элемента матрицы |

## Возвращаемое значение

Метод возвращает новый объект класса, от которого вызван. Для `Bitrix\Main\File\Image\Mask` это объект `Mask`.

## Особенности

Матрица строится так: вокруг центра стоят значения `-k`, в центре — `1 + 8k`. Чем меньше точность, тем больше коэффициент и тем сильнее эффект.

При значении `precision` меньше или равном нулю возвращается матрица из единиц: конструктор получает `null` и оставляет матрицу по умолчанию. Такой фильтр почти не меняет картинку.

## Примеры

**Пример.** Матрица с точностью 15 и с нулевой точностью:

```php
<?php
use Bitrix\Main\File\Image\Mask;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$sharpen = Mask::createSharpen(15)->getValue();
echo $sharpen[1][1] . PHP_EOL;

echo implode(' ', Mask::createSharpen(0)->getVector());
```

Код выведет `1.5333333333333` и `1 1 1 1 1 1 1 1 1`.

## Смотрите также

- [Image::filter](../filter.md)
- [Mask::getValue](get-value.md)
