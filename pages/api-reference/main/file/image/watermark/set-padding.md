---
title: Записать отступ Watermark::setPadding
description: Метод Watermark::setPadding записывает отступ водяного знака от края изображения, приводит значение к целому числу и возвращает сам объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод записывает отступ от края изображения. Отступ работает и как минимальное расстояние до края: ближе него знак не окажется.

Сигнатура метода в классе `Bitrix\Main\File\Image\Watermark`:

```php
public function setPadding($padding)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| padding\* | `int` | Отступ в пикселях |

## Возвращаемое значение

Метод возвращает `$this`, поэтому вызовы можно выстраивать цепочкой.

## Особенности

Метод приводит значение к `int`, отрицательные числа не отсекаются. Для центрального выравнивания отступ в расчете не вычитается, но ограничение «не ближе отступа к краю» действует и там.

## Примеры

**Пример.** Отступ задается числом:

```php
<?php
use Bitrix\Main\File\Image\Watermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = (new Watermark())->setPadding('15');

var_dump($watermark->getPadding());
```

Код выведет `int(15)`.

## Смотрите также

- [Watermark::getPadding](get-padding.md)
