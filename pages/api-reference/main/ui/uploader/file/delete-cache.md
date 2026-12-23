---
title: Удалить журнал файла File::deleteCache
description: Метод File::deleteCache удаляет журнал файла и убирает его хеш из сессии, но оставляет сам файл.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::deleteCache` удаляет журнал файла и убирает хеш файла из сессии. Класс `Package` вызывает его, если пользователь убрал файл из поля или начал загрузку заново.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\File`:

```php
public static function deleteCache(Package $package, array $file)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| package\* | `Package` | Задает пакет, из которого метод берет `CID` и путь к временному каталогу |
| file\* | `array` | Задает данные файла. Метод вычисляет хеш по ключам `id` и `name` так же, как метод [initHash](init-hash.md) |

## Возвращаемое значение

Метод ничего не возвращает. Если хеш не привязан к `CID` в текущей сессии, метод ничего не делает.

## Особенности

- Метод удаляет только журнал. Загруженные копии остаются во временном каталоге до очистки. Чтобы удалить и их, вызовите [deleteFile](delete-file.md) вместо `deleteCache`. После `deleteCache` метод `deleteFile` может не найти привязку хеша и ничего не удалить.
- Метод убирает из сессии одну запись хеша. Конструктор добавляет новую запись при каждом создании объекта, поэтому после нескольких запросов хеш может остаться привязанным.

### Что проверить перед вызовом {#security}

Метод проверяет только привязку хеша к `CID` в сессии. Он не проверяет идентификатор сессии `sessid` и права пользователя. Перед вызовом выполните действия:

1. Проверьте `sessid` функцией `check_bitrix_sessid`.
2. Проверьте право пользователя менять объект, к которому относится поле загрузки.
3. Задайте путь пакета в коде. Не берите его из запроса.

## Примеры

**Пример.** Код записывает журнал, удаляет его и проверяет, привязан ли файл к полю:

```php
<?php
use Bitrix\Main\IO\Directory;
use Bitrix\Main\UI\FileInputUtility;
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
    $logPath = $path . $file->getHash() . '/.log';

    // В рабочем коде до этого места проверьте check_bitrix_sessid() и права на объект
    File::deleteCache($package, ['id' => 'unit_passport']);

    var_dump(file_exists($logPath));
    var_dump(FileInputUtility::instance()->checkFile($package->getCid(), $file->getHash()));
}
finally
{
    File::deleteFile($package->getCid(), $file->getHash(), $path);
    Directory::deleteDirectory($path);
}
```

Код выведет:

```text
bool(false)
bool(false)
```

Код имитирует POST-запрос загрузчика, чтобы создать пакет. При настоящей загрузке класс `Package` сам создает объект. В блоке `finally` код удаляет временные файлы и убирает хеш файла из сессии.

## Смотрите также

- [File::deleteFile](delete-file.md)
- [File::saveLog](save-log.md)
- [FileInputUtility::checkFile](../../file-input-utility/check-file.md)
