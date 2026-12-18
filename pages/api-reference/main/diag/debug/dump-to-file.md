---
title: Записать дамп переменной в файл Debug::dumpToFile
description: Метод Debug::dumpToFile дописывает результат var_dump с подписью в файл относительно корня сайта. По умолчанию — файл __bx_log.log.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Debug::dumpToFile` дописывает дамп переменной в файл. Дамп тот же, что метод [dump](dump.md) возвращает строкой. Это результат функции `var_dump` с подписью, без HTML-тегов.

Сигнатура метода в классе `Bitrix\Main\Diag\Debug`:

```php
public static function dumpToFile($var, $varName = "", $fileName = "")
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| var\* | `mixed` | Задает переменную для дампа |
| varName | `string` | Задает подпись перед дампом. По умолчанию — `""`, тогда подписи нет |
| fileName | `string` | Задает путь к файлу относительно корня сайта, например `local/logs/debug.log`. По умолчанию — `""`, тогда метод пишет в файл `__bx_log.log` в корне сайта |

## Особенности

- Метод пишет в файл `$_SERVER['DOCUMENT_ROOT'] . '/' . $fileName`. Абсолютный путь не работает, а путь выше корня сайта начинается с `../`. Подробнее — в разделе [Куда методы пишут файл](index.md#files).
- При каждом вызове метод дописывает дамп в конец файла и добавляет перевод строки. После каждой записи остаются две пустые строки.
- Метод не создает каталоги и не выбрасывает исключения. Если записать файл не удалось, PHP выдает предупреждение.
- В отличие от [writeToFile](write-to-file.md), метод показывает типы значений и записывает любые объекты.

{% note warning "" %}

Файл внутри корня сайта можно открыть по HTTP, если веб-сервер не запрещает это. На рабочем сайте пишите файл вне корня сайта и удаляйте его после отладки.

{% endnote %}

## Примеры

**Пример.** Код записывает дамп объекта и логического значения во временный файл в корне сайта и выводит содержимое файла. Блок `finally` удаляет файл:

```php
<?php
use Bitrix\Main\Diag\Debug;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = $_SERVER['DOCUMENT_ROOT'] . '/demo_api_debug.log';

try
{
    $unit = new \stdClass();
    $unit->code = 'kg';

    Debug::dumpToFile($unit, 'unit', 'demo_api_debug.log');
    Debug::dumpToFile(false, 'active', 'demo_api_debug.log');

    echo file_get_contents($file);
}
finally
{
    if (file_exists($file))
    {
        unlink($file);
    }
}
```

Код выведет:

```text
unit:
object(stdClass)#405 (1) {
  ["code"]=>
  string(2) "kg"
}


active=bool(false)


```

Номер объекта после `#` зависит от числа объектов в запросе и может отличаться. Метод [writeToFile](write-to-file.md) записал бы `false` пустой строкой, а для объекта без `__toString` завершился бы ошибкой.

## Смотрите также

- [Debug::writeToFile](write-to-file.md)
- [Debug::dump](dump.md)
- [FileLogger](../file-logger/index.md)
