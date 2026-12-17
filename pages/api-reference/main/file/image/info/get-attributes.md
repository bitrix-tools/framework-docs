---
title: Получить атрибуты для тега img Info::getAttributes
description: Метод Info::getAttributes возвращает строку с атрибутами width и height, готовую для тега img.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод собирает из ширины и высоты готовую строку атрибутов. Ее подставляют в тег `img`, чтобы браузер зарезервировал место под картинку до ее загрузки.

Сигнатура метода в классе `Bitrix\Main\File\Image\Info`:

```php
public function getAttributes()
```

## Возвращаемое значение

Метод возвращает строку вида `width="320" height="240"`. Значения берутся из текущих ширины и высоты, даже если их не задавали.

## Особенности

Метод не экранирует значения и не проверяет их: строка собирается подстановкой чисел. Ширину и высоту перед вызовом стоит получить из файла, а не из пользовательского ввода.

## Примеры

**Пример.** Атрибуты подставляются в тег `img`:

```php
<?php
use Bitrix\Main\File\Image;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = tempnam(sys_get_temp_dir(), 'image') . '.png';
$resource = imagecreatetruecolor(320, 240);
imagepng($resource, $file);

$info = (new Image($file))->getInfo();

echo '<img src="photo.png" ' . $info->getAttributes() . ' alt="">';

unlink($file);
```

Код выведет `<img src="photo.png" width="320" height="240" alt="">`.

## Смотрите также

- [Info::getWidth](get-width.md)
- [Info::getHeight](get-height.md)
