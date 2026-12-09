---
title: Привести MIME-тип к стандартному виду MimeType::normalize
description: Метод MimeType::normalize переводит MIME-тип в нижний регистр, отбрасывает атрибуты и заменяет устаревшие варианты типов Excel, Word и JPEG.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `MimeType::normalize` приводит MIME-тип к стандартному виду. Этим методом ядро обрабатывает тип, который браузер передал при загрузке файла. Метод старого ядра `CFile::NormalizeContentType` устарел и вызывает `normalize`.

Сигнатура метода в классе `Bitrix\Main\Web\MimeType`:

```php
public static function normalize($contentType)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| contentType\* | `string` | Задает MIME-тип, например значение заголовка `Content-Type` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает MIME-тип в нижнем регистре без атрибутов. Если передана не строка или строка, которая после отбрасывания атрибутов и пробелов стала пустой, метод возвращает `application/octet-stream`.

## Особенности

Метод выполняет преобразования по порядку:

1. Переводит строку в нижний регистр и удаляет символы `\r`, `\n` и нулевой байт.
2. Отбрасывает атрибуты после `;` и пробелы по краям.
3. Заменяет тип на стандартный:
    - тип, в котором встречается `excel`, — на `application/vnd.ms-excel`,
    - тип, в котором встречается `word`, но нет `vnd.openxmlformats`, — на `application/msword`,
    - `image/pjpeg` и `image/jpg` — на `image/jpeg`.

Замена работает по вхождению подстроки. Тип `application/vnd.ms-excel.sheet.macroenabled.12` тоже станет `application/vnd.ms-excel`. Тип файлов `.docx` содержит `vnd.openxmlformats` и не меняется.

Метод не проверяет, что результат — правильный MIME-тип. Для проверки формата используйте [isValid](is-valid.md).

## Примеры

{% list tabs %}

- D7

  Код приводит к стандартному виду три типа:

  ```php
  <?php
  use Bitrix\Main\Web\MimeType;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  echo MimeType::normalize('Image/PJPEG') . PHP_EOL;
  echo MimeType::normalize('text/HTML; charset=UTF-8') . PHP_EOL;
  echo MimeType::normalize(null);
  ```

  Код выведет `image/jpeg`, `text/html` и `application/octet-stream`.

- Старое ядро

  Метод `CFile::NormalizeContentType` устарел и возвращает тот же результат:

  ```php
  <?php
  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  echo CFile::NormalizeContentType('Image/PJPEG');
  ```

{% endlist %}

## Смотрите также

- [MimeType::isValid](is-valid.md)
- [MimeType::getExtensionByMimeType](get-extension-by-mime-type.md)
