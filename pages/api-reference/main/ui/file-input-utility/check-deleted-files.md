---
title: Удалить отмеченные файлы FileInputUtility::checkDeletedFiles
description: Метод FileInputUtility::checkDeletedFiles удаляет файлы поля загрузки, которые пользователь отметил к удалению в форме.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FileInputUtility::checkDeletedFiles` читает из текущего запроса идентификаторы файлов, которые пользователь отметил к удалению. Метод удаляет те из них, которые привязаны к полю `controlId`, и возвращает их список.

Метод берет идентификаторы из параметра запроса `{controlId}_deleted`. Например, для поля `unit_documents` это массив `unit_documents_deleted[]`.

Шаблоны компонента `bitrix:main.file.input` удаляют файлы по-разному:

- Стандартный шаблон и шаблон `mobile` добавляют параметр в форму, когда пользователь убирает ранее сохраненный файл. Файл, который пользователь загрузил только что, поле удаляет сразу отдельным запросом.
- Шаблон `drag_n_drop` не добавляет параметр. Он сразу удаляет отдельным запросом любой файл, в том числе ранее сохраненный.

Сигнатура метода в классе `Bitrix\Main\UI\FileInputUtility`:

```php
public function checkDeletedFiles($controlId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| controlId\* | `string` | Задает имя поля, которое передали в метод [registerControl](register-control.md) |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает массив идентификаторов удаленных файлов в том виде, в котором они пришли в запросе. Приведите их к целому числу, прежде чем сравнивать с другими идентификаторами.

Массив пустой в трех случаях:

- в запросе нет параметра `{controlId}_deleted`,
- значение параметра — не массив,
- ни один файл из запроса не привязан к полю.

{% note warning "" %}

Метод удаляет файлы сразу, и восстановить их нельзя. Он читает параметры GET и POST и не проверяет ни идентификатор сессии в запросе, ни права. Перед вызовом проверьте идентификатор сессии функцией `check_bitrix_sessid` и право пользователя менять объект.

{% endnote %}

## Особенности

- Метод удаляет файл через `CFile::SaveFile` с ключами `old_file` и `del`, а тот вызывает `CFile::Delete`.
- Метод не проверяет, удалось ли удалить файл. Идентификатор попадает в результат, даже если файла уже нет.
- Если включен контроль дубликатов и в хранилище есть другие записи о файле с тем же содержимым, `CFile::Delete` может оставить запись и сам файл до удаления дубликатов. Идентификатор все равно попадет в результат.
- Удаленный файл остается в списке поля и проходит проверку [checkFiles](check-files.md). Исключите его из списка, который сохраняете, например функцией `array_diff`.
- Повторный вызов `checkDeletedFiles` в том же запросе снова вернет идентификатор удаленного файла.
- Если в запросе есть массив `data`, метод ищет параметр только внутри него.
- Метод не читает тело JSON.

## Примеры

**Пример.** Код имитирует запрос, в котором пользователь отметил к удалению два файла. К полю привязан только первый:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Context;
use Bitrix\Main\UI\FileInputUtility;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$session = Application::getInstance()->getSession();
$controls = $session[FileInputUtility::SESSION_LIST] ?? null;

$utility = FileInputUtility::instance();
$cid = $utility->registerControl('', 'demo_api_documents');

$file = [
    'name' => 'demo_api_scan.txt',
    'type' => 'text/plain',
    'MODULE_ID' => 'main',
];
$ownId = (int)\CFile::SaveFile($file + ['content' => 'Unit passport'], 'main');
$foreignId = (int)\CFile::SaveFile($file + ['content' => 'Unit warranty'], 'main');

try
{
    $utility->registerFile($cid, $ownId);

    Context::getCurrent()->getRequest()->modifyByQueryString(http_build_query([
        'demo_api_documents_deleted' => [$ownId, $foreignId],
    ]));

    $deletedIds = array_map('intval', $utility->checkDeletedFiles('demo_api_documents'));

    var_dump($deletedIds === [$ownId]);
    var_dump(is_array(\CFile::GetFileArray($foreignId)));

    $fileIds = $utility->checkFiles('demo_api_documents', [$ownId]);
    echo count($fileIds) . PHP_EOL;
    echo count(array_diff($fileIds, $deletedIds));
}
finally
{
    \CFile::Delete($ownId);
    \CFile::Delete($foreignId);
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
bool(true)
1
0
```

Метод удалил первый файл и не тронул второй. Удаленный файл по-прежнему проходит `checkFiles`, поэтому код исключает его через `array_diff`. В блоке `finally` код удаляет список файлов примера и возвращает прежний список полей сессии.

## Смотрите также

- [FileInputUtility::checkFiles](check-files.md)
- [FileInputUtility::unRegisterFile](un-register-file.md)
- [HttpRequest::modifyByQueryString](../../http-request/modify-by-query-string.md)
