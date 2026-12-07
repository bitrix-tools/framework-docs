---
title: Записать содержимое FileEntry::putContents
description: Абстрактный метод putContents записывает данные в файл; реализация File создает каталог, снимает защиту от записи и возвращает число байтов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод записывает данные в файл. В базовом классе метод абстрактный, реализация в ядре одна — `File::putContents`.

Сигнатура метода в классе `Bitrix\Main\IO\FileEntry`:

```php
abstract public function putContents($data);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `mixed` | Задает данные для записи — строку, массив строк или ресурс потока. Метод передает их в функцию PHP `file_put_contents` без изменений |

`File::putContents` принимает второй параметр `$flags` со значением по умолчанию `REWRITE`. С флагом `APPEND` класса `File` данные дописываются в конец файла.

| Флаг | Значение | Поведение |
| --- | --- | --- |
| `REWRITE` | `0` | Заменяет содержимое файла |
| `APPEND` | `1` | Дописывает данные в конец |

## Возвращаемое значение

`File::putContents` возвращает `int` — число записанных байтов, или `false` при ошибке.

Перед записью реализация создает каталог файла, если его нет, и снимает защиту от записи с существующего файла.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\IO\InvalidPathException` | Файл лежит в корне файловой системы, например `/demo-units.txt`, или не существует каталог первого уровня пути, например `/missing` в пути `/missing/a/demo-units.txt` |
| `\ErrorException` | Создать каталог файла не удалось, и настройка `exception_handling` в файле `.settings.php` превращает предупреждения PHP `E_WARNING` в исключения |

## Примеры

**Пример.** Код записывает строку в файл и выводит число записанных байтов:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '/upload/demo-units.txt');
echo $file->putContents('demo-units'); // 10
```

Результат — `10`.

**Пример.** Код дописывает строку в конец файла и выводит содержимое:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '/upload/demo-units.txt');
$file->putContents('kg');
$file->putContents(' m', File::APPEND);
echo $file->getContents(); // kg m
```

Результат — `kg m`.

## Смотрите также

- [FileEntry::getContents](get-contents.md)
- [File::putFileContents](../file/put-file-contents.md)
