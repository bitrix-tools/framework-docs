---
title: Получить HTML поля FileInput::show
description: Метод FileInput::show возвращает HTML поля выбора файлов и показывает в нем уже сохраненные файлы.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FileInput::show` возвращает HTML поля и подключает его скрипты и стили. В поле можно сразу показать сохраненные файлы.

Сигнатура метода в классе `Bitrix\Main\UI\FileInput`:

```php
public function show($values = array(), $getDataFromRequest = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| values | `int`, `array` | Файлы, которые нужно показать. По умолчанию — пустой массив, поле без файлов. Варианты описаны в разделе [Значения поля](show.md#values) |
| getDataFromRequest | `bool` | Не влияет на результат. По умолчанию — `false` |

## Значения поля {#values}

| Значение | Что показывает поле |
| --- | --- |
| Идентификатор файла, например `145` | Один файл с именем поля из настройки `name` |
| Массив с ключом `tmp_name` | Один временный файл, который еще не сохранен |
| Массив «имя поля формы — идентификатор» | Несколько файлов, у каждого свое имя поля |

Для нескольких файлов используйте в ключах имена, которые не совпадут с именами новых файлов. Например, при настройке `name` со значением `DOCUMENT_FILE[n#IND#]` подойдет ключ `DOCUMENT_FILE[145]`.

## Возвращаемое значение

Метод возвращает HTML-разметку поля, `string`. Чтобы вывести ее, используйте `echo`.

## Особенности

- Если включен источник `medialib` или `fileDialog`, метод сразу выводит на страницу скрипты диалога выбора. Вызывайте его там, где допустим вывод.
- Если файла с переданным идентификатором нет, поле не показывает его и не сообщает об ошибке.
- Поле рассчитано на административный раздел: класс использует его стили.

## Примеры

**Пример.** Код сохраняет временный файл, показывает его в поле и проверяет, что имя файла попало в разметку. В блоке `finally` код удаляет файл:

```php
<?php
use Bitrix\Main\UI\FileInput;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$fileId = (int)CFile::SaveFile([
    'name' => 'demo-report.txt',
    'type' => 'text/plain',
    'content' => 'demo',
], 'main');

try
{
    $html = FileInput::createInstance([
        'name' => 'DOCUMENT_FILE[n#IND#]',
        'id' => 'document_file',
    ])->show([
        'DOCUMENT_FILE[' . $fileId . ']' => $fileId,
    ]);

    var_dump(str_contains($html, 'demo-report.txt'));
}
finally
{
    CFile::Delete($fileId);
}
```

Код выведет `bool(true)`.

## Смотрите также

- [FileInput::createInstance](create-instance.md)
- [FileInput::__construct](construct.md)
- [Поле выбора файлов FileInput](../../../../ui/file-input.md)
