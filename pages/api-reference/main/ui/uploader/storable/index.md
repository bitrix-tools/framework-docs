---
title: Storable — хранилище загруженных файлов
description: 'Интерфейс Bitrix\Main\UI\Uploader\Storable описывает хранилище, в которое подсистема загрузки Uploader помещает принятые файлы и их фрагменты.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UI\Uploader`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `Storable` описывает хранилище, в которое подсистема [Uploader](../../../../../ui/uploader.md) помещает принятый файл. Хранилище получает временный файл PHP, переносит его в свой каталог или в облако и возвращает новый путь, размер и тип.

Обычно своя реализация не нужна. Чтобы выбрать готовое хранилище, задайте параметр `storage` объекта `Uploader`. Описание параметра — в статье [Загрузка файлов Uploader](../../../../../ui/uploader.md).

Реализуйте интерфейс, если сами вызываете метод `saveFile` класса [File](../file/index.md) и хотите определить, куда и как записывать данные.

## Методы интерфейса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [copy](copy.md) | Сохраняет файл или его фрагмент в хранилище | |

## Готовые реализации {#implementations}

| Класс | Куда сохраняет | Особенности |
| --- | --- | --- |
| `Bitrix\Main\UI\Uploader\Storage` | Во временный каталог загрузки на диске | Собирает фрагменты в один файл. Подсистема использует этот класс по умолчанию |
| `Bitrix\Main\UI\Uploader\CloudStorage` | В облачное хранилище модуля `clouds` | Наследует `Storage`. Если для файла нет подходящего облачного хранилища, оставляет его на диске. Без модуля `clouds` конструктор выбрасывает `Bitrix\Main\NotImplementedException` |

Метод `setStorage` класса `Package` создает хранилище по параметру `storage`. Он выбирает `CloudStorage`, если ключ `cloud` равен `true`, модуль `clouds` установлен, а значение `upload_max_filesize` в настройках PHP не меньше 5 Мб. В остальных случаях метод создает `Storage`. Передать в `setStorage` свой класс нельзя.

## Создать свое хранилище {#custom}

Реализуйте метод [copy](copy.md) и добавьте в класс метод `flushDescriptor()` без параметров. Интерфейс не объявляет этот метод, но `File::saveFile` вызывает его после каждого сохраненного фрагмента. Без него загрузка по частям завершится ошибкой. Если хранилище не держит файл открытым между вызовами, оставьте тело метода пустым.

Другой способ — унаследовать класс `Storage`, в котором метод `flushDescriptor` уже есть, и переопределить `copy`.

## Примеры

**Пример.** Класс `DemoDiskStorage` записывает файл в каталог на диске и поддерживает фрагменты. Для примера код создает временный файл и передает его в хранилище. В конце код удаляет временный каталог:

```php
<?php
use Bitrix\Main\Error;
use Bitrix\Main\IO\Directory;
use Bitrix\Main\IO\File;
use Bitrix\Main\Result;
use Bitrix\Main\UI\Uploader\Storable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoDiskStorage implements Storable
{
    public function copy($path, array $file)
    {
        $result = new Result();

        // У файла по ссылке вместо tmp_name есть ключ tmp_url. Хранилище его не поддерживает
        $source = $file['tmp_name'] ?? '';
        if (isset($file['tmp_url']) || $source === '' || !File::isFileExists($source))
        {
            return $result->addError(new Error('Временный файл не найден', 'DEMO_NO_SOURCE'));
        }

        Directory::createDirectory($path);
        $target = $path . '/' . $file['code'];

        // Фрагмент записываем со смещения start, целый файл — с начала
        $isChunk = isset($file['start']);
        $content = File::getFileContents($source);
        $handle = fopen($target, $isChunk ? 'cb' : 'wb');
        if (!$handle)
        {
            return $result->addError(new Error('Не удалось открыть файл', 'DEMO_NOT_OPENED'));
        }

        fseek($handle, (int)($file['start'] ?? 0));
        $written = fwrite($handle, $content);
        fclose($handle);

        if ($written !== strlen($content))
        {
            return $result->addError(new Error('Не удалось записать файл', 'DEMO_NOT_WRITTEN'));
        }

        return $result->setData([
            'tmp_name' => $target,
            'size' => $isChunk ? $file['~size'] : $file['size'],
            'type' => $file['type'],
        ]);
    }

    // Файл закрыт после каждого вызова copy, поэтому тело метода пустое
    public function flushDescriptor(): void
    {
    }
}

$directory = rtrim(CTempFile::GetDirectoryName(1, ['demo_api_storage']), '/');
Directory::createDirectory($directory);

try
{
    $source = $directory . '/source.tmp';
    File::putFileContents($source, 'Unit list');

    $result = (new DemoDiskStorage())->copy($directory . '/file1700000000', [
        'code' => 'default',
        'tmp_name' => $source,
        'type' => 'text/plain',
        'size' => 9,
    ]);

    if ($result->isSuccess())
    {
        $data = $result->getData();
        echo basename($data['tmp_name']) . ' ' . $data['size'] . PHP_EOL;
        echo File::getFileContents($data['tmp_name']);
    }
}
finally
{
    Directory::deleteDirectory($directory);
}
```

Код выведет:

```text
default 9
Unit list
```

## Смотрите также

- [Загрузка файлов Uploader](../../../../../ui/uploader.md)
- [File](../file/index.md)
- [Result](../../../result/index.md)
