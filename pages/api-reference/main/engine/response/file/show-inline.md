---
title: Задать, показывать ли файл в браузере File::showInline
description: Метод File::showInline просит браузер показать файл, а не скачать. Работает только для изображений из таблицы файлов. Браузер всегда скачивает файл с диска.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::showInline` задает, просить ли браузер показать файл, а не скачать его. От значения зависит заголовок `Content-Disposition` — `inline` или `attachment`.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\File`:

```php
public function showInline($enabled)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| enabled\* | `bool` | Задает, показывать ли файл в браузере. Если параметр равен `true`, ответ просит браузер показать файл. Метод приводит значение к `bool` |

## Возвращаемое значение

Метод возвращает текущий объект ответа.

## Особенности

- Метод `send` показывает в браузере только изображения с известными шириной и высотой. Остальные файлы браузер скачивает, даже если вызвать `showInline(true)`.
- Ответ `File` не передает размеры изображения. Поэтому браузер всегда скачивает файл с диска, даже изображение.
- Чтобы показать изображение в браузере, используйте наследника [BFile](../b-file/index.md). Класс `BFile` отдает файл из таблицы файлов, где есть ширина и высота.
- У наследника [ResizedImage](../resized-image/index.md) показ в браузере включен по умолчанию. Чтобы браузер скачал изображение, вызовите `showInline(false)`.

## Примеры

**Пример.** Код включает показ в браузере и выводит значение:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Engine\Response\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$response = new File(Application::getDocumentRoot() . '/upload/export/report.pdf', null, 'application/pdf');
$response->showInline(1);

var_dump($response->isShowInline());
```

Код выведет `bool(true)`.

Метод привел число `1` к `true`. Клиент все равно получит заголовок `Content-Disposition: attachment`, потому что ответ `File` отдает файл с диска.

## Смотрите также

- [File::isShowInline](is-show-inline.md)
- [BFile](../b-file/index.md)
