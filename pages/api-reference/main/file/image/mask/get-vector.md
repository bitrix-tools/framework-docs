---
title: Получить матрицу массивом Mask::getVector
description: Метод Mask::getVector возвращает все числа матрицы одним плоским массивом слева направо, строка за строкой.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод разворачивает матрицу в один массив: числа идут слева направо, строка за строкой. Такой массив ждет `convolveImage` в старых версиях Imagick.

Сигнатура метода в классе `Bitrix\Main\File\Image\Mask`:

```php
public function getVector()
```

## Возвращаемое значение

Метод возвращает `array` из девяти чисел для матрицы 3 на 3 — по три числа на каждую строку.

## Примеры

**Пример.** Матрица резкости с точностью 4 раскладывается в массив:

```php
<?php
use Bitrix\Main\File\Image\Mask;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo implode(' ', array_map(static fn($value) => round($value, 2), Mask::createSharpen(4)->getVector()));
```

Код выведет `-0.25 -0.25 -0.25 -0.25 3 -0.25 -0.25 -0.25 -0.25`.

## Смотрите также

- [Mask::getValue](get-value.md)
