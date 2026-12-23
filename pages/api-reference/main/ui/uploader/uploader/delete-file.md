---
title: Удалить временный файл Uploader::deleteFile
description: Метод Uploader::deleteFile удаляет временный файл загрузки и все его копии по хешу файла.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Uploader::deleteFile` удаляет временный файл и все его копии. Вызывайте метод в обработчике `onFileIsUploaded` после того, как сохранили файл в постоянное хранилище.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\Uploader`:

```php
public function deleteFile($hash)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| hash\* | `string` | Хеш файла. Обработчик события получает его первым аргументом |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод работает внутри запроса загрузки и удаляет только файлы этой загрузки. Для другого хеша и вне такого запроса метод ничего не делает и не сообщает об ошибке.
- Временный файл в облачном хранилище метод не удаляет.

## Примеры

**Пример.** Страница проверяет, что пользователь авторизован, принимает файл, сохраняет его и сразу удаляет временный файл:

```php
<?php
use Bitrix\Main\UI\Uploader\Uploader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER;

if (!$USER->IsAuthorized())
{
    http_response_code(403);
    die('Нет доступа');
}

$uploader = new Uploader([
    'controlId' => 'documentScan',
    'allowUpload' => 'I',
]);

$uploader->setHandler(
    'onFileIsUploaded',
    function ($hash, &$file, &$log, &$cidLog, &$error) use ($uploader)
    {
        $fileId = (int)CFile::SaveFile($file['files']['default'], 'main');
        if ($fileId <= 0)
        {
            $error = 'Файл не сохранен';

            return false;
        }

        $uploader->deleteFile($hash);
        $file['file_id'] = $fileId;

        return true;
    }
);

if (!$uploader->checkPost())
{
    echo 'В запросе нет данных загрузки';
}
```

Если авторизованный пользователь откроет страницу в браузере, код выведет `В запросе нет данных загрузки`. При загрузке страница вернет JSON с идентификатором сохраненного файла. Неавторизованный пользователь получит ответ `Нет доступа` с кодом 403.

## Смотрите также

- [Uploader::checkPost](check-post.md)
- [Uploader::setHandler](set-handler.md)
