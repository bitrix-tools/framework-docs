---
title: Получить ширину Rectangle::getWidth
description: Метод Rectangle::getWidth возвращает ширину прямоугольника в пикселях.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает ширину прямоугольника. В расчете рамки это ширина области, которую берут из картинки, либо ширина результата — в зависимости от того, какой прямоугольник передан.

Сигнатура метода в классе `Bitrix\Main\File\Image\Rectangle`:

```php
public function getWidth()
```

## Возвращаемое значение

Метод возвращает `int` — ширину в пикселях.

## Примеры

**Пример.** Ширина читается у созданного прямоугольника:

```php
<?php
use Bitrix\Main\File\Image\Rectangle;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo (new Rectangle(640, 480))->getWidth();
```

Код выведет `640`.

## Смотрите также

- [Rectangle::getHeight](get-height.md)
- [Rectangle::resize](resize.md)
