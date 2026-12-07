---
title: Сделать доступным для записи FileSystemEntry::markWritable
description: Абстрактный метод markWritable выставляет права на запись; файл получает BX_FILE_PERMISSIONS, каталог — BX_DIR_PERMISSIONS.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод выставляет файлу или каталогу права, которые разрешают запись. В базовом классе метод абстрактный.

Сигнатура метода в классе `Bitrix\Main\IO\FileSystemEntry`:

```php
abstract public function markWritable();
```

## Возвращаемое значение

Метод ничего не возвращает.

| Реализация | Права |
| --- | --- |
| `File::markWritable` | `BX_FILE_PERMISSIONS` |
| `Directory::markWritable` | `BX_DIR_PERMISSIONS` |

Если сменить права не удалось, метод завершается без исключения и не сообщает об ошибке.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\IO\FileNotFoundException` | Записи нужного типа по пути нет. Для `File` нужен файл, для `Directory` — каталог |

## Примеры

**Пример.** Код выставляет права на запись, если файл есть и защищен от записи:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '/upload/demo-units.txt');
if ($file->isExists() && !$file->isWritable())
{
    $file->markWritable();
}
```

Результат — права меняются, метод ничего не возвращает.

## Смотрите также

- [FileSystemEntry::getPermissions](get-permissions.md)
- [FileSystemEntry::delete](delete.md)
