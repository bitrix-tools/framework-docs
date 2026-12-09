---
title: Получить MIME-тип по расширению MimeType::getByFileExtension
description: Метод MimeType::getByFileExtension возвращает MIME-тип для расширения файла из встроенного списка или application/octet-stream.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `MimeType::getByFileExtension` возвращает MIME-тип для расширения файла. Метод ищет расширение во встроенном списке, который возвращает [getMimeTypeList](get-mime-type-list.md). Содержимое файла метод не проверяет.

Сигнатура метода в классе `Bitrix\Main\Web\MimeType`:

```php
public static function getByFileExtension($extension)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| extension\* | `string` | Задает расширение файла без точки, например `pdf`. Регистр не важен |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает MIME-тип строкой. Если расширения нет в списке, метод возвращает `application/octet-stream`.

## Особенности

Метод переводит расширение в нижний регистр: `PDF` и `pdf` дают одинаковый результат.

Расширение с точкой метод не найдет: для `.pdf` он вернет `application/octet-stream`. Чтобы получить тип по имени файла, используйте [getByFilename](get-by-filename.md).

## Примеры

**Пример.** Код выводит типы для трех расширений:

```php
<?php
use Bitrix\Main\Web\MimeType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo MimeType::getByFileExtension('PDF') . PHP_EOL;
echo MimeType::getByFileExtension('webp') . PHP_EOL;
echo MimeType::getByFileExtension('xyz');
```

Код выведет `application/pdf`, `image/webp` и `application/octet-stream`.

## Смотрите также

- [MimeType::getByFilename](get-by-filename.md)
- [MimeType::getExtensionByMimeType](get-extension-by-mime-type.md)
