---
title: Создать копии изображения Uploader::checkCanvases
description: Метод Uploader::checkCanvases создает недостающие копии загруженного изображения на сервере и накладывает водяной знак.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Uploader::checkCanvases` создает копии изображения, которых нет среди загруженных, и накладывает водяной знак. Вызывайте метод в обработчике `onFileIsUploaded`.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\Uploader`:

```php
public function checkCanvases($hash, &$file, $canvases = array(), $watermark = array())
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| hash\* | `string` | Хеш файла. Обработчик события получает его первым аргументом |
| file\* | `array` | Данные файла из обработчика. Метод добавляет копии в массив по ссылке |
| canvases | `array` | Копии, которые нужны. Ключ — имя копии, значение — массив с ключами `width`, `height` и `quality`. По умолчанию — пустой массив |
| watermark | `array` | Параметры водяного знака в формате метода `CFile::ResizeImageFile`. По умолчанию — пустой массив, без водяного знака |

## Возвращаемое значение

Метод возвращает массив `$file` с добавленными копиями. Копии лежат в ключе `files` под своими именами. У каждой копии есть ключи `tmp_name`, `url`, `size` и `type`.

## Особенности

- Метод делает копии из копии `default` и сохраняет пропорции изображения. Копию, которая уже есть в массиве, метод не меняет.
- Водяной знак метод накладывает только на копии, которые создает сам. Копия `default` остается без него.
- Передавайте `quality` — качество JPEG в процентах — вместе с размерами. Без этого ключа PHP сообщит об обращении к несуществующему ключу массива.
- Если создать копию не удалось, метод добавит ей ключ `error`. При непустом `$watermark` этот ключ появляется и у созданных копий, поэтому проверяйте, что файл из `tmp_name` существует.

## Примеры

**Пример.** В обработчике массив `$file` уже заполнен. Чтобы пример работал без загрузки, код сам готовит временное изображение 400 × 200 пикселей и массив `$file`, а затем создает копию `preview` не больше 100 пикселей по каждой стороне:

```php
<?php
use Bitrix\Main\UI\Uploader\Uploader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$dir = CTempFile::GetDirectoryName(1);
CheckDirPath($dir);

$image = imagecreatetruecolor(400, 200);
imagejpeg($image, $dir . 'default');

$file = [
    'files' => [
        'default' => [
            'tmp_name' => $dir . 'default',
            'url' => '/demo/default',
            'type' => 'image/jpeg',
        ],
    ],
];

$uploader = new Uploader(['controlId' => 'documentScan']);
$uploader->checkCanvases('demo', $file, [
    'preview' => [
        'width' => 100,
        'height' => 100,
        'quality' => 90,
    ],
]);

[$width, $height] = getimagesize($file['files']['preview']['tmp_name']);

echo $width . 'x' . $height;
```

Код выведет `100x50`: копия сохранила пропорции исходного изображения.

## Смотрите также

- [Uploader::__construct](construct.md)
- [Uploader::setHandler](set-handler.md)
- [Загрузка файлов Uploader](../../../../../ui/uploader.md)
