---
title: Проверить привязку файла FileInputUtility::checkFile
description: Метод FileInputUtility::checkFile проверяет, привязан ли файл к идентификатору CID поля загрузки в этой сессии.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FileInputUtility::checkFile` проверяет, есть ли файл в списке файлов `CID`. Используйте его, если запрос содержит `CID`. Например, скрипт `ajax.php` компонента `bitrix:main.file.input` вызывает метод, прежде чем отдать файл на скачивание. Если известен только `controlId`, вызовите [checkFiles](check-files.md).

Сигнатура метода в классе `Bitrix\Main\UI\FileInputUtility`:

```php
public function checkFile($CID, $fileId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| CID\* | `string` | Задает идентификатор поля, который вернул метод [registerControl](register-control.md) |
| fileId\* | `int` | Задает идентификатор файла |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает:

- `true`, если файл есть в списке этого `CID`,
- `false`, если файла в списке нет или в текущей сессии нет списка для этого `CID`, например `CID` создан в сессии другого пользователя.

## Особенности

- Метод не проверяет срок регистрации. Перед вызовом проверьте `CID` методом [isCidRegistered](is-cid-registered.md) — он удалит устаревший `CID` вместе со списком файлов.
- Приводите идентификатор файла из запроса к целому числу до вызова. Метод сравнивает идентификаторы нестрого.

## Примеры

**Пример.** Код дважды регистрирует поле, привязывает файл с идентификатором `145` к первому `CID` и проверяет его для обоих:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\UI\FileInputUtility;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$session = Application::getInstance()->getSession();
$controls = $session[FileInputUtility::SESSION_LIST] ?? null;

$utility = FileInputUtility::instance();
$cid = $utility->registerControl('', 'demo_api_documents');
$otherCid = $utility->registerControl('', 'demo_api_documents');

try
{
    $utility->registerFile($cid, 145);

    var_dump($utility->checkFile($cid, 145));
    var_dump($utility->checkFile($otherCid, 145));
}
finally
{
    $session->remove(FileInputUtility::SESSION_VAR_PREFIX . $otherCid);
    $session->remove(FileInputUtility::SESSION_VAR_PREFIX . $cid);
    $session->remove(FileInputUtility::SESSION_LIST);
    if ($controls !== null)
    {
        $session->set(FileInputUtility::SESSION_LIST, $controls);
    }
}
```

Код выведет:

```text
bool(true)
bool(false)
```

В блоке `finally` код удаляет списки файлов примера и возвращает прежний список полей сессии.

## Смотрите также

- [FileInputUtility::checkFiles](check-files.md)
- [FileInputUtility::registerFile](register-file.md)
- [UI\Uploader\File](../uploader/file/index.md)
