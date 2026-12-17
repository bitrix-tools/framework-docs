---
title: Получить высоту Rectangle::getHeight
description: Метод Rectangle::getHeight возвращает высоту прямоугольника в пикселях.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает высоту прямоугольника. В расчете рамки это высота области, которую берут из картинки, либо высота результата — в зависимости от того, какой прямоугольник передан.

Сигнатура метода в классе `Bitrix\Main\File\Image\Rectangle`:

```php
public function getHeight()
```

## Возвращаемое значение

Метод возвращает `int` — высоту в пикселях.

## Примеры

**Пример.** Высота читается у созданного прямоугольника:

```php
<?php
use Bitrix\Main\File\Image\Rectangle;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo (new Rectangle(640, 480))->getHeight();
```

Код выведет `480`.

## Смотрите также

- [Rectangle::getWidth](get-width.md)
