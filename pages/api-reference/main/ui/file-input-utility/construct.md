---
title: Создать объект FileInputUtility::__construct
description: Конструктор FileInputUtility создает отдельный объект класса. Объект берет данные о полях и файлах из сессии.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `FileInputUtility::__construct` создает отдельный объект класса. У конструктора нет параметров, его тело пустое. Обычно достаточно общего объекта, который возвращает метод [instance](instance.md).

Сигнатура метода в классе `Bitrix\Main\UI\FileInputUtility`:

```php
public function __construct()
```

## Особенности

Новый объект видит те же поля и файлы, что и общий. Все объекты класса работают с одними данными сессии.

## Примеры

**Пример.** Код привязывает файл с идентификатором `145` через общий объект, а проверяет его через новый:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\UI\FileInputUtility;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$session = Application::getInstance()->getSession();
$controls = $session[FileInputUtility::SESSION_LIST] ?? null;

$cid = FileInputUtility::instance()->registerControl('', 'demo_api_documents');

try
{
    FileInputUtility::instance()->registerFile($cid, 145);

    $utility = new FileInputUtility();
    var_dump($utility === FileInputUtility::instance());
    var_dump($utility->checkFile($cid, 145));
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
bool(false)
bool(true)
```

В блоке `finally` код удаляет список файлов примера и возвращает прежний список полей сессии.

## Смотрите также

- [FileInputUtility::instance](instance.md)
