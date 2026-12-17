---
title: Освободить ресурсы Image::clear
description: Метод Image::clear освобождает изображение, загруженное в память, и сбрасывает ресурс движка.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод освобождает память, занятую изображением. Его вызывают, когда обработка закончена, а объект `Image` еще нужен для других файлов.

Сигнатура метода в классе `Bitrix\Main\File\Image`:

```php
public function clear()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Деструктор движка вызывает этот метод сам, поэтому отдельный вызов нужен только для длинной обработки, где важно освободить память раньше. Объект `Image` после вызова остается рабочим: путь к файлу сохраняется, и изображение можно загрузить заново.

Вызов безопасен и без загруженного изображения: если ресурса нет, метод ничего не делает.

## Примеры

**Пример.** Изображение освобождается, а затем загружается заново:

```php
<?php
use Bitrix\Main\File\Image;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.png';
$resource = imagecreatetruecolor(320, 240);
imagepng($resource, $file);

$image = new Image($file);
$image->load();
$image->clear();

var_dump($image->load());
echo $image->getWidth() . 'x' . $image->getHeight();

$image->clear();
unlink($file);
```

Код выведет `bool(true)` и `320x240`.

## Смотрите также

- [Image::load](load.md)
- [Image::save](save.md)
