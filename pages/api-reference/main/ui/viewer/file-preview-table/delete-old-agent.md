---
title: Удалить старые превью агентом FilePreviewTable::deleteOldAgent
description: Метод FilePreviewTable::deleteOldAgent — функция агента, который раз в сутки удаляет старые превью файлов. Метод вызывает deleteOld и возвращает объект Callback с тем же вызовом для следующего запуска.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FilePreviewTable::deleteOldAgent` — функция агента, который удаляет старые превью файлов. Метод вызывает [deleteOld](delete-old.md) с теми же аргументами и возвращает объект `Bitrix\Main\Type\Callback` с вызовом самого себя. По этому объекту система агентов запускает метод снова. Как работают агенты с объектом `Callback` — в разделе [Зарегистрировать агента без строки PHP-кода](../../../../../framework/background-jobs.md#agent-callback).

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\FilePreviewTable`:

```php
public static function deleteOldAgent($dayToDeath = 22, $portion = 20)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| dayToDeath | `int` | Задает срок в днях, который метод передает в [deleteOld](delete-old.md). По умолчанию — `22` |
| portion | `int` | Задает, сколько записей метод обрабатывает за вызов. По умолчанию — `20` |

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Type\Callback`. Объект вызывает `FilePreviewTable::deleteOldAgent` с теми же аргументами, которые получил метод.

## Особенности

- Модуль `main` регистрирует агента при установке — вызов `FilePreviewTable::deleteOldAgent` без аргументов с интервалом `86400` секунд. Первый запуск — в 03:30 следующего дня. Метод берет значения по умолчанию `22` и `20` и возвращает объект с ними, поэтому после первого запуска система агентов хранит вызов с аргументами `[22,20]`.
- Агент удаляет не больше `portion` записей за запуск. Если старых превью больше, агент удалит остальные в следующие запуски.
- Метод удаляет превью всего сайта так же, как метод [deleteOld](delete-old.md).

## Примеры

{% note warning "" %}

Метод удаляет старые превью всего сайта, а не только записи примера. Пример 1 вызывает метод, только если других старых превью на сайте нет. На сайте, где модуль `transformer` уже конвертировал файлы для просмотрщика, старые превью обычно есть, и пример выведет только строку «На сайте есть другие старые превью, пример не вызывает deleteOldAgent».

{% endnote %}

**Пример 1.** Код создает старую запись превью со своими файлами и вызывает метод так же, как система агентов. Затем код выводит объект для следующего запуска и проверяет, что метод удалил запись. Блок `finally` удаляет файлы, запись и пустой каталог `demo_api_preview` в каталоге загрузок:

```php
<?php
use Bitrix\Main\Config\Option;
use Bitrix\Main\IO\Directory;
use Bitrix\Main\ORM\Query\Query;
use Bitrix\Main\Type\Date;
use Bitrix\Main\Type\DateTime;
use Bitrix\Main\UI\Viewer\FilePreviewTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

function demoApiSaveFile(string $name): int
{
    return (int)CFile::SaveFile([
        'name' => $name,
        'type' => 'text/plain',
        'content' => $name . ' ' . uniqid('', true),
        'MODULE_ID' => 'main',
    ], 'demo_api_preview');
}

$fileIds = [];
$rowId = 0;

try
{
    // Старая запись превью: последний раз ее отдавали 30 дней назад
    $fileIds[] = $sourceId = demoApiSaveFile('demo_api_source.txt');
    $fileIds[] = $previewId = demoApiSaveFile('demo_api_preview.txt');
    $rowId = (int)FilePreviewTable::add([
        'FILE_ID' => $sourceId,
        'PREVIEW_ID' => $previewId,
        'TOUCHED_AT' => (new DateTime())->add('-30 days'),
    ])->getId();

    // Те же условия отбора, что в deleteOld: превью старше 22 дней
    $candidates = FilePreviewTable::query()
        ->setSelect(['ID'])
        ->where(Query::filter()
            ->logic('or')
            ->whereNull('TOUCHED_AT')
            ->where('TOUCHED_AT', '<', (new Date())->add('-22 day')))
        ->where(Query::filter()
            ->logic('or')
            ->whereNotNull('PREVIEW_ID')
            ->whereNull('PREVIEW_IMAGE_ID'))
        ->fetchAll();
    $candidateIds = array_map('intval', array_column($candidates, 'ID'));

    // Агент удаляет превью всего сайта, поэтому код вызывает его, только если отобрана лишь запись примера
    if ($candidateIds === [$rowId])
    {
        $callback = FilePreviewTable::deleteOldAgent(22, 1);

        echo get_class($callback) . ': ' . implode('::', $callback->getCallback())
            . ' ' . json_encode($callback->getArguments()) . PHP_EOL;
        echo 'Запись ' . (FilePreviewTable::getRowById($rowId) ? 'осталась' : 'удалена');
    }
    else
    {
        echo 'На сайте есть другие старые превью, пример не вызывает deleteOldAgent';
    }
}
finally
{
    foreach ($fileIds as $fileId)
    {
        CFile::Delete($fileId);
    }

    if ($rowId > 0)
    {
        FilePreviewTable::delete($rowId);
    }

    // Удаляем каталог примера, если в нем не осталось файлов
    $path = $_SERVER['DOCUMENT_ROOT'] . '/' . Option::get('main', 'upload_dir', 'upload') . '/demo_api_preview';
    if (is_dir($path))
    {
        $files = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($path, FilesystemIterator::SKIP_DOTS));
        if (iterator_count($files) === 0)
        {
            Directory::deleteDirectory($path);
        }
    }
}
```

Если других старых превью на сайте нет, код выведет:

```text
Bitrix\Main\Type\Callback: Bitrix\Main\UI\Viewer\FilePreviewTable::deleteOldAgent [22,1]
Запись удалена
```

**Пример 2.** Код находит агента модуля `main` и выводит его вызов и интервал:

```php
<?php
require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$agents = CAgent::GetList([], [
    'MODULE_ID' => 'main',
    'NAME' => '%FilePreviewTable%deleteOldAgent%',
]);

while ($agent = $agents->Fetch())
{
    echo $agent['NAME'] . PHP_EOL;
    echo 'Интервал: ' . $agent['AGENT_INTERVAL'] . ' с, активен: ' . $agent['ACTIVE'];
}
```

Код выведет:

```text
{"type":"agent.callback.v1","callback":["Bitrix\\Main\\UI\\Viewer\\FilePreviewTable","deleteOldAgent"],"arguments":[22,20]}
Интервал: 86400 с, активен: Y
```

Агент хранит вызов в формате JSON. Формат JSON экранирует обратную косую черту в имени класса. Если модуль `main` зарегистрировал агента при установке и агент еще не запускался, список `arguments` пустой.

## Смотрите также

- [FilePreviewTable::deleteOld](delete-old.md)
- [Агенты и фоновые задачи](../../../../../framework/background-jobs.md)
