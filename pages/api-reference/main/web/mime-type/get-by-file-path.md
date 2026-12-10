---
title: Определить MIME-тип файла на диске MimeType::getByFilePath
description: Метод MimeType::getByFilePath определяет MIME-тип по содержимому файла на диске через расширение PHP fileinfo.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `MimeType::getByFilePath` определяет MIME-тип по содержимому файла на диске. Метод создает объект `Bitrix\Main\IO\File` и вызывает его метод `getContentType`, который читает файл функцией `finfo_file`. Расширение файла на результат не влияет.

В старом ядре похожую задачу решает `CFile::GetContentType`. `CFile::GetContentType` при неудаче определяет тип по расширению, а `getByFilePath` — нет.

Сигнатура метода в классе `Bitrix\Main\Web\MimeType`:

```php
public static function getByFilePath($filePath)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath\* | `string` | Задает полный путь к файлу в файловой системе сервера |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает MIME-тип, который определила функция `finfo_file`, например `image/png` или `text/plain`. Если функции не удалось определить тип, метод возвращает `false`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\IO\InvalidPathException` | Путь пустой, не является строкой, содержит нулевой байт или `..` выводит его выше корня |
| `\Bitrix\Main\IO\FileNotFoundException` | Файла нет или по пути находится каталог. Символическая ссылка на каталог исключения не вызывает |

## Примеры

{% list tabs %}

- D7

  Код определяет тип файла и проверяет, что это изображение:

  ```php
  <?php
  use Bitrix\Main\IO\FileNotFoundException;
  use Bitrix\Main\Web\MimeType;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  $path = $_SERVER['DOCUMENT_ROOT'] . '/upload/photo.jpg';

  try
  {
      $mimeType = MimeType::getByFilePath($path);
      echo MimeType::isImage($mimeType) ? 'Изображение: ' . $mimeType : 'Не изображение';
  }
  catch (FileNotFoundException $exception)
  {
      echo 'Файл не найден';
  }
  ```

- Старое ядро

  Метод `CFile::GetContentType` определяет тип функцией `mime_content_type`, затем по данным изображения, а при неудаче — по расширению:

  ```php
  <?php
  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  echo CFile::GetContentType($_SERVER['DOCUMENT_ROOT'] . '/upload/photo.jpg');
  ```

{% endlist %}

## Смотрите также

- [MimeType::getByContent](get-by-content.md)
- [MimeType::getByFilename](get-by-filename.md)
