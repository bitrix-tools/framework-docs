---
title: Работа с изображениями
description: 'Обработка изображений в Bitrix Framework: класс File\Image, движки GD2 и Imagick, загрузка, изменение размера, фильтры, водяные знаки и сохранение через CFile.'
---

В Bitrix Framework доступна библиотека для обработки изображений. Она позволяет загружать изображения, изменять их и сохранять результат. Работа не зависит от выбранного движка обработки.

Основной класс библиотеки — [Bitrix\Main\File\Image](../api-reference/main/file/image/index.md).

## Выбрать API для задачи

Выбирайте API по исходным данным и нужному результату.

-  `CFile` — работа с файловым хранилищем сайта. Метод `CFile::SaveFile($arFile, $strSavePath, $forceRandom = false, $skipExtension = false, $dirAdd = '')` сохраняет файл и возвращает его идентификатор, а `CFile::GetFileArray($fileId)` получает данные сохраненного файла по идентификатору.

-  `CFile::ResizeImageGet($file, $arSize, $resizeType = BX_RESIZE_IMAGE_PROPORTIONAL, $bInitSizes = false, $arFilters = false, ...)` — получение миниатюры для вывода на странице. Метод создает уменьшенную копию в кеше и повторно использует ее при следующих вызовах с теми же параметрами.

   Параметры:

   -  `$file` — идентификатор сохраненного файла или массив его данных из `CFile::GetFileArray()`.

   -  `$arSize` — массив с ключами `width` и `height`.

   -  `$resizeType` — `BX_RESIZE_IMAGE_PROPORTIONAL`, `BX_RESIZE_IMAGE_PROPORTIONAL_ALT` или `BX_RESIZE_IMAGE_EXACT`. Значения констант совпадают с `Image::RESIZE_*`, режимы описаны в разделе [Изменить размер изображения](#resize).

   -  `$bInitSizes` — `true`, чтобы заполнить размеры созданной копии в результате.

   -  `$arFilters` — фильтры для копии. Если параметр не передан, метод применяет фильтр резкости со значением `15`. Пустой массив `[]` отключает все фильтры. Каждый элемент массива описывает один фильтр. Элемент `['name' => 'sharpen', 'precision' => 15]` — резкость, применяется при `precision` больше `0`. Элемент `['name' => 'watermark', ...]` — водяной знак.

   Основные ключи фильтра `watermark`:

   -  `type` — `text` для текстового знака, без этого ключа знак — изображение,

   -  `file` — абсолютный путь к изображению знака,

   -  `text`, `font` и `color` — текст, путь к TTF-файлу шрифта и цвет в HEX для текстового знака,

   -  `position` — положение, от `tl` до `br` или от `topleft` до `bottomright`, по умолчанию правый нижний угол,

   -  `size` — размер знака: `small`, `medium` (по умолчанию) или `big`. Для знака-изображения значение `real` оставляет исходный размер,

   -  `alpha_level` — непрозрачность от `0` до `100`.

   Результат:

   -  Массив с ключами `src`, `width`, `height` и `size`. У созданной копии `width`, `height` и `size` равны `0`, если `$bInitSizes` не равен `true`.

   -  Данные исходного изображения, если уменьшение не нужно и фильтры не переданы.

   -  `false`, если файл не найден.

-  `Bitrix\Main\File\Image` — обработка файла по абсолютному пути на диске. Используйте класс, если нужно задать последовательность операций, например повернуть изображение, применить фильтр и сохранить результат в другом формате. Загрузку, обработку, сохранение и освобождение памяти вызывайте в своем коде.

Методы [File\Image::save()](../api-reference/main/file/image/save.md) и [File\Image::saveAs()](../api-reference/main/file/image/save-as.md) записывают файл на диск, но не регистрируют результат в файловом хранилище и не создают кеш миниатюр. Если обработанный файл должен получить идентификатор для файлового поля, подготовьте массив методом `CFile::MakeFileArray()` и сохраните его через `CFile::SaveFile()`. Второй параметр `SaveFile()` — подпапка внутри `/upload/`, например код модуля, а не абсолютный путь. При ошибке метод возвращает `false`. Подробнее — в разделе [Как работать с файлами](../get-started/directory-structure.md#working-with-files).

```php
$fileArray = \CFile::MakeFileArray('/home/bitrix/www/sticker_resized.gif');
$fileId = \CFile::SaveFile($fileArray, 'my.module');

if (!$fileId)
{
    // файл не сохранен
}
```

Классический API `CFile` и библиотека `File\Image` связаны. Метод `CFile::ResizeImageGet()` вызывает `CFile::ResizeImageFile()`, который использует `Bitrix\Main\File\Image` для обработки. Настройка движка `main.imageEngine` действует и на этот сценарий. Переходить на прямые вызовы `File\Image` только ради выбора Imagick не требуется.

## Выбрать движок обработки изображений

Библиотека поддерживает два движка. Интерфейс класса `Bitrix\Main\File\Image` одинаковый для обоих вариантов.

-  GD2 — для базовых операций, работает без настройки. Используется по умолчанию: если сервис `main.imageEngine` не описан, класс `Image` создает движок `Bitrix\Main\File\Image\Gd`.

-  Imagick — для обработки больших изображений, анимированных GIF и сложных фильтров. Параметр `jpegLoadSize` задает уменьшение JPEG при чтении, чтобы сэкономить память.

### Движок GD2

Движок `Bitrix\Main\File\Image\Gd` использует встроенное в PHP-расширение GD2. Он подходит для большинства задач:

-  изменить размер,

-  повернуть изображение,

-  наложить водяной знак,

-  применить базовые фильтры.

GD2 поддерживает формат WebP, если PHP собран с соответствующей библиотекой.

Если нужно явно указать движок, добавьте ключ `main.imageEngine` в существующую секцию `services` файла `/bitrix/.settings.php`. Остальные настройки файла не меняйте:

```php
return [
    'services' => [
        'value' => [
            'main.imageEngine' => [
                'className' => '\Bitrix\Main\File\Image\Gd',
                'singleton' => false,
            ],
        ],
        'readonly' => true,
    ],
];
```

### Движок Imagick

Движок `Bitrix\Main\File\Image\Imagick` использует расширение Imagick на основе библиотеки ImageMagick. Он поддерживает анимированные GIF и сложные операции.

#### Установить расширение

Расширение Imagick не входит в стандартную поставку PHP, но доступно в виртуальной машине VMBitrix.

Чтобы включить расширение, выполните команды в меню виртуальной машины:

```text
/root/menu.sh
Manage pool web servers
Manage PHP extensions
Enable imagick extension
```

#### Настроить движок

Прежде чем указывать Imagick в настройках, проверьте, что расширение загружено: `extension_loaded('imagick')` должна вернуть `true`. Без расширения `load()` завершится фатальной ошибкой, и перестанут создаваться миниатюры, в том числе через `CFile::ResizeImageGet()`.

Чтобы использовать Imagick, укажите его в настройках сервиса `main.imageEngine` в файле `/bitrix/.settings.php`.

Параметры конструктора Imagick:

-  `allowAnimatedImages` — `bool`, по умолчанию `false`. При `false` читается только первый кадр, при `true` обрабатываются все кадры анимированного GIF,

-  `maxSize` — массив `[ширина, высота]`, по умолчанию не задан. Максимальные допустимые размеры изображения,

-  `substImage` — `string`, по умолчанию не задан. Путь к изображению-заглушке, которое подставляется при превышении `maxSize`,

-  `jpegLoadSize` — массив `[ширина, высота]`, по умолчанию не задан. Уменьшает JPEG при чтении, чтобы сэкономить память.

```php
return [
    'services' => [
        'value' => [
            'main.imageEngine' => [
                'className' => '\Bitrix\Main\File\Image\Imagick',
                'singleton' => false,
                'constructorParams' => [
                    null,
                    [
                        'allowAnimatedImages' => true,
                        'maxSize' => [10000, 10000],
                        'substImage' => '/home/bitrix/www/image.png',
                        'jpegLoadSize' => [2000, 2000],
                    ],
                ],
            ],
        ],
        'readonly' => true,
    ],
];
```

Ключ `'singleton' => false` в обоих примерах обязателен. Без него сервис создает один экземпляр движка на весь запрос, и все объекты `Image` используют его. Тогда при работе с несколькими изображениями сразу `load()` первого объекта загрузит файл, заданный последним, а `clear()` освободит чужое изображение.

Первый элемент `constructorParams` — путь к файлу. Для сервиса он равен `null`: файл задает объект `Image`, а движок получает его позже.

## Загрузить изображение в память

Чтобы безопасно загрузить изображение и сэкономить ресурсы, выполните три шага.

### 1\. Создать объект изображения

Создайте объект `\Bitrix\Main\File\Image` и передайте путь к файлу:

```php
use Bitrix\Main\File\Image;

$image = new Image('/home/bitrix/www/sticker.gif');
```

Этот шаг не загружает изображение в память. Он связывает объект с файлом на диске.

### 2\. Получить метаданные

Получите информацию о файле, чтобы проверить параметры до выделения ресурсов.

```php
$info = $image->getInfo();

if ($info !== null)
{
    echo $info->getWidth(); // ширина
}
```

Метод [getInfo()](../api-reference/main/file/image/get-info.md) возвращает объект [Bitrix\Main\File\Image\Info](../api-reference/main/file/image/info/index.md) или `null`, если файла нет или он не распознан как изображение. Используйте геттеры:

-  `getWidth()` — ширина в пикселях,

-  `getHeight()` — высота в пикселях,

-  `getMime()` — MIME-тип,

-  `getFormat()` — тип изображения, константа PHP `IMAGETYPE_*`. Для поддерживаемых форматов она совпадает с `Image::FORMAT_*`, но `getInfo()` распознает и другие форматы, например TIFF, PSD и ICO. Поддержку формата проверяет [Info::isSupported()](../api-reference/main/file/image/info/is-supported.md).

Для JPEG-файлов получите EXIF-данные методом [getExifData()](../api-reference/main/file/image/get-exif-data.md). Методу нужно расширение PHP exif: без него на GD метод вернет пустой массив, и ориентация будет считаться равной `1`. На Imagick без расширения exif метод читает данные из загруженного изображения, поэтому вызывайте его после `load()`.

```php
$exif = $image->getExifData();
$orientation = $exif['Orientation'] ?? 1;
```

Ориентацию из EXIF применяйте после загрузки изображения — об этом в разделе [Исправить ориентацию](#orientation).

{% note info "" %}

Метод объекта изображения `$image->exceedsMaxSize()` можно вызвать до `load()`. Он возвращает `true`, если изображение больше лимита `maxSize` хотя бы по одной стороне, и `false`, если опция `maxSize` не задана. Ограничение при загрузке проверяет только Imagick, движок GD размеры не ограничивает. Чтобы не загружать большой файл в память, сравните размеры из `getInfo()` с допустимыми до вызова `load()`.

{% endnote %}

### 3\. Загрузить изображение

Вызовите метод `load()`, чтобы загрузить изображение в память:

```php
if ($image->load())
{
    // изображение успешно загружено и готово к обработке
}
```

Метод вернет `false`, если файла нет, формат не поддерживается, файл поврежден или — для Imagick — превышен лимит `maxSize` без `substImage`. Если `substImage` задан, при превышении лимита Imagick вернет `true` и подставит изображение-заглушку.

## Обработать изображение

После успешной загрузки выполните обработку изображения с помощью методов класса `Bitrix\Main\File\Image`.

### Доступные методы

-  [rotate($angle, $bgColor)](../api-reference/main/file/image/rotate.md) — повернуть по часовой стрелке,

-  [flipVertical()](../api-reference/main/file/image/flip-vertical.md) — отразить по вертикали,

-  [flipHorizontal()](../api-reference/main/file/image/flip-horizontal.md) — отразить по горизонтали,

-  [autoRotate($orientation)](../api-reference/main/file/image/auto-rotate.md) — исправить ориентацию по EXIF,

-  [setOrientation($orientation)](../api-reference/main/file/image/set-orientation.md) — записать значение ориентации в метаданные. Пиксели не меняются, движок GD значение не сохраняет. Чтобы повернуть изображение, используйте `rotate()` или `autoRotate()`,

-  [resize($source, $destination)](../api-reference/main/file/image/resize.md) — изменить размер,

-  [blur($sigma)](../api-reference/main/file/image/blur.md) — размыть изображение,

-  [filter($mask)](../api-reference/main/file/image/filter.md) — применить фильтр на основе свертки,

-  [drawWatermark($watermark)](../api-reference/main/file/image/draw-watermark.md) — наложить водяной знак,

-  [getWidth()](../api-reference/main/file/image/get-width.md), [getHeight()](../api-reference/main/file/image/get-height.md), [getDimensions()](../api-reference/main/file/image/get-dimensions.md) — получить актуальные размеры.

Методы обработки возвращают `bool`: `true` при успехе, `false` — при ошибке. Методы `getWidth()` и `getHeight()` возвращают `int`, метод `getDimensions()` — объект `Bitrix\Main\File\Image\Rectangle`.

Фон при повороте по умолчанию — непрозрачный черный, он закрашивает свободные области при углах, не кратных 90°. Чтобы задать другой цвет, передайте вторым параметром `rotate()` объект [Bitrix\Main\File\Image\Color](../api-reference/main/file/image/color/index.md).

### Исправить ориентацию {#orientation}

Некоторые камеры не поворачивают изображение, а записывают ориентацию в EXIF. Без обработки такие изображения отображаются под углом. Чтобы исправить ориентацию, вызовите [autoRotate($orientation)](../api-reference/main/file/image/auto-rotate.md) после успешного `load()`: без загруженного изображения поворот не выполняется. Метод ожидает значение ориентации от 1 до 8, как определено в стандарте EXIF.

Метод возвращает `false`, если ориентация равна `1` и исправлять нечего, а также для изображения-заглушки, подставленного вместо файла, который превысил `maxSize`.

```php
use Bitrix\Main\File\Image;

$image = new Image('/home/bitrix/www/photo.jpg');

if ($image->load())
{
    $exif = $image->getExifData();
    $orientation = $exif['Orientation'] ?? 1;
    $image->autoRotate($orientation);
}
```

### Подготовить параметры

Для работы с методами обработки используйте дополнительные классы:

-  [Bitrix\Main\File\Image\Color](../api-reference/main/file/image/color/index.md) — задает цвет в формате RGBA,

-  [Bitrix\Main\File\Image\Rectangle](../api-reference/main/file/image/rectangle/index.md) — описывает область изображения: ширину, высоту, смещение,

-  [Bitrix\Main\File\Image\Mask](../api-reference/main/file/image/mask/index.md) — определяет матрицу фильтра 3×3,

-  [Bitrix\Main\File\Image\ImageWatermark](../api-reference/main/file/image/image-watermark/index.md) — графический водяной знак,

-  [Bitrix\Main\File\Image\TextWatermark](../api-reference/main/file/image/text-watermark/index.md) — текстовый водяной знак.

### Примеры обработки

Рассмотрите типовые сценарии работы с изображениями.

#### Изменить размер изображения {#resize}

```php
use Bitrix\Main\File\Image;
use Bitrix\Main\File\Image\Rectangle;

$image = new Image('/home/bitrix/www/sticker.gif');

if ($image->load())
{
    // Исходный прямоугольник по текущим размерам изображения
    $source = new Rectangle($image->getWidth(), $image->getHeight());

    // Целевой прямоугольник с максимальными размерами
    $destination = new Rectangle(400, 400);

    // Корректируем прямоугольники с учетом режима пропорций
    if ($source->resize($destination, Image::RESIZE_PROPORTIONAL))
    {
        $image->resize($source, $destination);
    }

    $image->saveAs('/home/bitrix/www/sticker_resized.gif');
}
```

Метод [Rectangle::resize()](../api-reference/main/file/image/rectangle/resize.md) вычисляет, нужно ли изменять размеры, и при необходимости корректирует один из прямоугольников: в пропорциональных режимах — `$destination`, в `RESIZE_EXACT` — `$source`. Метод возвращает `true`, если размеры изменились.

Режимы изменения размера:

-  `Image::RESIZE_PROPORTIONAL` — вписать изображение целиком: коэффициент — минимальный из двух, `$destination` уменьшается до размеров результата,

-  `Image::RESIZE_PROPORTIONAL_ALT` — сопоставить большую сторону исходника с шириной `$destination`, а меньшую — с высотой,

-  `Image::RESIZE_EXACT` — заполнить `$destination`: исходный прямоугольник обрезается по центру до нужных пропорций.

Пропорциональные режимы не увеличивают изображение. Если исходник меньше цели по обеим сторонам, `Rectangle::resize()` вернет `false`, а в `$destination` запишет размеры исходника.

#### Применить фильтр резкости

```php
use Bitrix\Main\File\Image;
use Bitrix\Main\File\Image\Mask;

$image = new Image('/home/bitrix/www/sticker.gif');

if ($image->load())
{
    $image->filter(Mask::createSharpen(15));
    $image->saveAs('/home/bitrix/www/sticker_sharp.gif');
}
```

Метод `Mask::createSharpen($precision)` строит матрицу повышения резкости. Коэффициент равен `1 / $precision`, поэтому чем больше значение, тем слабее эффект. Передавайте положительное целое число: при `0` и меньше используется матрица по умолчанию. Метод `CFile::ResizeImageGet()` применяет резкость со значением `15`.

#### Наложить водяной знак

Добавьте полупрозрачный графический водяной знак. Непрозрачность задайте числом от `0.0` (полностью прозрачный) до `1.0` (непрозрачный), по умолчанию `1.0`.

```php
use Bitrix\Main\File\Image;
use Bitrix\Main\File\Image\ImageWatermark;

$image = new Image('/home/bitrix/www/sticker.gif');

if ($image->load())
{
    $watermark = new ImageWatermark('/home/bitrix/www/watermark.png');
    $watermark->setAlpha(0.7); // непрозрачность 70 %
    $image->drawWatermark($watermark);
    $image->saveAs('/home/bitrix/www/sticker_watermark.gif');
}
```

Для текстового водяного знака используйте `Image\TextWatermark($text, $font, Color $color = null)`. Параметр `$font` — абсолютный путь к TTF-файлу шрифта. Если файла нет, `drawWatermark()` вернет `false`. Текст автоматически конвертируется в UTF-8 из кодировки текущего сайта.

## Сохранить изображение

После обработки сохраните результат с помощью метода [saveAs()](../api-reference/main/file/image/save-as.md) или [save()](../api-reference/main/file/image/save.md).

Метод `saveAs()` принимает три параметра:

-  `$file` — путь к файлу, куда сохранить изображение,

-  `$quality` — качество сжатия от `1` до `100`, по умолчанию `95`,

-  `$format` — формат изображения: `Image::FORMAT_PNG`, `Image::FORMAT_JPEG`, `Image::FORMAT_GIF`, `Image::FORMAT_BMP` или `Image::FORMAT_WEBP`. По умолчанию `null` — сохраняется формат исходного файла.

Метод `save()` принимает один параметр `$quality` со значением по умолчанию `95`. Система сохраняет изображение в исходный файл, который задан при создании объекта. Проверьте, что перезапись файла допустима в сценарии скрипта.

Методы `saveAs()` и `save()` возвращают `bool`: `true`, если файл записан. На движке GD качество учитывается только для JPEG и WebP.

Метод `clear()` освобождает память, которая занята изображением. При уничтожении объекта он вызывается автоматически, поэтому в коротких примерах выше его нет. Вызывайте `clear()` явно, чтобы освободить память сразу, — это важно при обработке множества файлов в цикле.

```php
use Bitrix\Main\File\Image;

$image = new Image('/home/bitrix/www/sticker.gif');

if ($image->load())
{
    // ... после обработки
    $image->saveAs('/home/bitrix/www/resized_sticker.gif', 95, Image::FORMAT_GIF);
    // Освобождаем память
    $image->clear();
}
```

{% note info "" %}

Убедитесь, что веб-сервер может записывать файлы в указанную папку.

{% endnote %}
