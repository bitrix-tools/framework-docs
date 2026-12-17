---
title: Получить матрицу строками Mask::getValue
description: Метод Mask::getValue возвращает матрицу свертки массивом строк.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает матрицу в том виде, в каком ее ждет `imageconvolution`: массив строк, по три числа в каждой. Этим методом пользуется движок на GD и новый движок на Imagick.

Сигнатура метода в классе `Bitrix\Main\File\Image\Mask`:

```php
public function getValue()
```

## Возвращаемое значение

Метод возвращает `array` — матрицу строками.

## Примеры

**Пример.** Матрица резкости выводится по строкам:

```php
<?php
use Bitrix\Main\File\Image\Mask;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (Mask::createSharpen(15)->getValue() as $row)
{
    echo implode(' ', array_map(static fn($value) => round($value, 4), $row)) . PHP_EOL;
}
```

Код выведет три строки:

```text
-0.0667 -0.0667 -0.0667
-0.0667 1.5333 -0.0667
-0.0667 -0.0667 -0.0667
```

## Смотрите также

- [Mask::getVector](get-vector.md)
- [Mask::createSharpen](create-sharpen.md)
