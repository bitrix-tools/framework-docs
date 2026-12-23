---
title: Снять привязку файла к полю FileInputUtility::unRegisterFile
description: Метод FileInputUtility::unRegisterFile убирает идентификатор файла из списка файлов поля загрузки в сессии.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FileInputUtility::unRegisterFile` убирает идентификатор файла из списка файлов `CID`. Сам файл метод не удаляет.

Значение `true` подтверждает, что файл был привязан к полю. Например, `ajax.php` компонента `bitrix:main.file.input` удаляет файл через `CFile::Delete`, только если метод вернул `true`.

Сигнатура метода в классе `Bitrix\Main\UI\FileInputUtility`:

```php
public function unRegisterFile($CID, $fileId)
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

- `true`, если нашел файл в списке и убрал его,
- `false`, если файла в списке нет или в сессии нет списка для этого `CID`.

## Особенности

- За один вызов метод убирает одну запись. Если код привязал файл дважды, после первого вызова файл останется в списке.
- Приводите идентификатор файла из запроса к целому числу до вызова. Метод сравнивает идентификаторы нестрого.
- Метод не проверяет срок регистрации. Перед вызовом проверьте `CID` из запроса методом [isCidRegistered](is-cid-registered.md).
- Метод меняет список только одного `CID`. Если файл привязан к другому `CID` того же поля, метод [checkFiles](check-files.md) по-прежнему оставит его в результате.

## Примеры

**Пример.** Код привязывает файл с идентификатором `145` и дважды снимает привязку:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\UI\FileInputUtility;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$session = Application::getInstance()->getSession();
$controls = $session[FileInputUtility::SESSION_LIST] ?? null;

$utility = FileInputUtility::instance();
$cid = $utility->registerControl('', 'demo_api_documents');

try
{
    $utility->registerFile($cid, 145);

    var_dump($utility->unRegisterFile($cid, 145));
    var_dump($utility->unRegisterFile($cid, 145));
}
finally
{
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

В блоке `finally` код удаляет список файлов примера и возвращает прежний список полей сессии.

## Смотрите также

- [FileInputUtility::registerFile](register-file.md)
- [FileInputUtility::checkDeletedFiles](check-deleted-files.md)
- [UI\Uploader\FileRemoved](../uploader/file-removed/index.md)
