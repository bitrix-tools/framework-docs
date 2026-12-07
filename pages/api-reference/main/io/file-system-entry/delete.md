---
title: Удалить FileSystemEntry::delete
description: Абстрактный метод delete удаляет запись; файл удаляется через unlink, каталог — вместе с содержимым.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод удаляет запись. В базовом классе метод абстрактный. Файл и каталог удаляются по-разному.

Сигнатура метода в классе `Bitrix\Main\IO\FileSystemEntry`:

```php
abstract public function delete();
```

## Возвращаемое значение

Возвращает `bool`.

| Реализация | Поведение |
| --- | --- |
| `File::delete` | Удаляет файл и возвращает `true` или `false` в зависимости от результата. Если файла нет или по пути каталог, возвращает `true` и ничего не удаляет |
| `Directory::delete` | Удаляет каталог вместе с подкаталогами и файлами и возвращает `true`. Если по пути ничего нет, тоже возвращает `true`. Если по пути лежит файл или символическая ссылка, удаляет их. Ошибку удаления сообщает исключением |

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\IO\FileDeleteException` | `Directory::delete` не смогла удалить файл или каталог. Метод останавливается на первой ошибке, часть содержимого к этому моменту уже удалена |

## Примеры

**Пример.** Код удаляет файл и выводит результат:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '/upload/demo-units.txt');
var_dump($file->delete()); // bool(true)
```

Результат — `bool(true)`, файл удален.

## Смотрите также

- [FileSystemEntry::isExists](is-exists.md)
- [FileSystemEntry::rename](rename.md)
