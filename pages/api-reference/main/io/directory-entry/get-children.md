---
title: Получить содержимое DirectoryEntry::getChildren
description: Абстрактный метод getChildren возвращает записи каталога; реализация Directory отдает объекты File и Directory.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает содержимое каталога. В базовом классе метод абстрактный, реализация в ядре одна — `Directory::getChildren`.

Сигнатура метода в классе `Bitrix\Main\IO\DirectoryEntry`:

```php
abstract public function getChildren();
```

## Возвращаемое значение

`Directory::getChildren` возвращает `array` — массив объектов `FileSystemEntry`. Для каждого элемента каталога, кроме `.` и `..`, метод создает объект `Directory`, если элемент является каталогом, иначе объект `File`. Символическая ссылка на каталог попадает в результат как `Directory`.

Метод не сортирует записи и не обходит подкаталоги. Если каталог не удалось открыть, например из-за прав, метод при настройках по умолчанию возвращает пустой массив.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\IO\FileNotFoundException` | По пути нет каталога. Путь не существует или ведет к файлу |
| `\ErrorException` | Каталог не удалось открыть, и настройка `exception_handling` в файле `.settings.php` превращает предупреждения PHP `E_WARNING` в исключения |

## Примеры

**Пример.** Код выводит имена записей каталога загрузок и отмечает, где каталог, а где файл:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\Directory;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$dir = new Directory(Application::getDocumentRoot() . '/upload');
foreach ($dir->getChildren() as $entry)
{
    echo $entry->isDirectory() ? 'каталог: ' : 'файл: ';
    echo $entry->getName(), PHP_EOL;
}
```

Результат — по строке на запись, например `каталог: iblock` или `файл: demo-units.txt`.

## Смотрите также

- [DirectoryEntry::createSubdirectory](create-subdirectory.md)
- [FileSystemEntry::getName](../file-system-entry/get-name.md)
