---
title: Удалить временный файл File::deleteFile
description: Метод File::deleteFile удаляет временный файл со всеми копиями и убирает его хеш из сессии.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::deleteFile` удаляет каталог файла вместе со всеми копиями и журналом, а также убирает хеш из сессии. Вызывайте его, когда обработчик уже сохранил файл в постоянное хранилище.

Если у вас есть объект `Uploader`, вызовите его метод `deleteFile($hash)`. Он сам подставит `CID` и путь к временному каталогу.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public static function deleteFile($cid, $hash, $path)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| cid\* | `string` | Задает идентификатор поля загрузки `CID` |
| hash\* | `string` | Задает хеш файла из [getHash](get-hash.md) или обработчика события |
| path\* | `string` | Задает путь к временному каталогу загрузки с косой чертой в конце |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает:

- `true`, если хеш был привязан к `CID` в текущей сессии,
- `false`, если привязки нет.

Если привязки нет, метод ничего не удаляет.

## Особенности

- Значение `true` не гарантирует, что файлы удалены. Метод не проверяет результат удаления и возвращает `true`, даже если каталога нет.
- Метод удаляет только файлы внутри каталога. Не создавайте в нем подкаталоги, иначе метод завершится ошибкой PHP.
- За один вызов метод убирает из сессии одну запись хеша. Конструктор добавляет новую запись при каждом создании объекта, поэтому после нескольких запросов хеш может остаться привязанным, хотя файла уже нет.
- Метод не удаляет файл из облачного хранилища.

### Что проверить перед вызовом {#security}

Метод проверяет только привязку хеша к `CID` в сессии пользователя. Остальное проверяет ваш код:

1. Проверьте идентификатор сессии функцией `check_bitrix_sessid`.
2. Проверьте право пользователя менять объект, к которому относится поле загрузки.
3. Задайте `path` в коде. Не берите путь из запроса, потому что метод удаляет файлы в том каталоге, который ему передали.

## Примеры

**Пример.** Код записывает журнал файла и удаляет его. Второй вызов не находит привязки:

```php
<?php
use Bitrix\Main\IO\Directory;
use Bitrix\Main\UI\Uploader\File;
use Bitrix\Main\UI\Uploader\Package;

// Запрос загрузчика с одним файлом
$_SERVER['REQUEST_METHOD'] = 'POST';
$_POST['bxu_info'] = ['filesCount' => 1];

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$path = \CTempFile::GetDirectoryName(1);
$package = new Package($path, 'unit_documents', 'pIndex1');
$file = new File($package, [
    'id' => 'unit_passport',
    'name' => 'passport.txt',
    'type' => 'text/plain',
    'size' => 10,
]);

try
{
    $file->saveLog();

    // В рабочем коде до этого места проверьте check_bitrix_sessid() и права на объект
    var_dump(File::deleteFile($package->getCid(), $file->getHash(), $path));
    var_dump(is_dir($path . $file->getHash()));

    var_dump(File::deleteFile($package->getCid(), $file->getHash(), $path));
}
finally
{
    Directory::deleteDirectory($path);
}
```

Код выведет:

```text
bool(true)
bool(false)
bool(false)
```

Код имитирует POST-запрос загрузчика, чтобы создать пакет. При настоящей загрузке класс `Package` сам создает объект. В блоке `finally` код удаляет временные файлы.

## Смотрите также

- [File::deleteCache](delete-cache.md)
- [File::viewFile](view-file.md)
- [FileInputUtility::checkFile](../../file-input-utility/check-file.md)
- [Загрузка файлов Uploader](../../../../../ui/uploader.md)
