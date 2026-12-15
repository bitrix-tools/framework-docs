---
title: FileLogger — логгер, который пишет в файл
description: Класс Bitrix\Main\Diag\FileLogger записывает сообщения PSR-3 в файл и ограничивает его размер. Когда файл больше лимита, логгер копирует его в файл с суффиксом .old и очищает.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Diag`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `FileLogger` — логгер PSR-3, который дописывает сообщения в конец файла. Используйте его для отладки и сообщений модуля, которые читают на сервере. Для записи в системный журнал подходит `SysLogger`, для журнала событий — `EventLogger`. Сравнение трех классов — в таблице на странице [Logger](../logger/index.md#implementations).

Создайте объект [конструктором](construct.md) или опишите логгер в секции `loggers` файла `.settings.php` и получите его из фабрики [LoggerFactory](../logger-factory/index.md). Во втором случае администратор меняет файл и уровень без правок кода.

**Пример.** Код пишет два сообщения во временный файл. Блок `finally` удаляет файл:

```php
<?php
use Bitrix\Main\Diag\FileLogger;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = sys_get_temp_dir() . '/demo_api_units.log';

try
{
    $logger = new FileLogger($file);
    $logger->info("Import started\n");
    $logger->error("Unit {code} not found\n", ['code' => 'kg']);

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
Import started
Unit kg not found
```

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает логгер для файла и задает максимальный размер файла | |

## Как логгер пишет в файл {#write}

При каждом сообщении логгер открывает файл, блокирует его для других процессов, дописывает строку и закрывает файл. Если файла нет, логгер создает его при первом сообщении.

- Логгер не добавляет перевод строки в конец сообщения. Добавляйте `\n` в сообщение сами.
- Права нового файла зависят от `umask` процесса PHP. Логгер не использует константу `BX_FILE_PERMISSIONS`.
- Логгер не создает каталог для файла. Если открыть файл не удалось, сообщение теряется, а PHP выдает предупреждение. Логгер не выбрасывает исключение.

## Ротация файла {#rotation}

Перед записью логгер сравнивает размер файла с максимальным размером из [конструктора](construct.md). Если файл больше, логгер копирует его в файл с тем же именем и суффиксом `.old`, очищает основной файл и записывает сообщение.

Логгер хранит только одну копию. Следующая ротация перезаписывает файл `.old`.

Старые сообщения могут пропасть. Если создать копию не удалось, например нет прав на файл `.old`, логгер все равно очищает основной файл.

## Как изменить ротацию {#extend}

Чтобы хранить несколько копий или сжимать их, переопределите в наследнике защищенный метод `rotateLog()`. Логгер вызывает его перед очисткой файла. Метод читает путь к файлу из защищенного свойства `$fileName`. Очищать файл в методе не нужно — это делает логгер.

**Пример.** Наследник сохраняет каждую копию в отдельный файл с номером:

```php
<?php
use Bitrix\Main\Diag\FileLogger;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoHistoryLogger extends FileLogger
{
    private int $number = 0;

    protected function rotateLog()
    {
        $this->number++;
        copy($this->fileName, $this->fileName . '.' . $this->number);
    }
}

$file = sys_get_temp_dir() . '/demo_api_units.log';

try
{
    $logger = new DemoHistoryLogger($file, 5);
    $logger->info('first message');
    $logger->info('second message');
    $logger->info('third message');

    echo file_get_contents($file . '.1') . "\n";
    echo file_get_contents($file . '.2') . "\n";
    echo file_get_contents($file);
}
finally
{
    foreach ([$file, $file . '.1', $file . '.2'] as $path)
    {
        if (file_exists($path))
        {
            unlink($path);
        }
    }
}
```

Код выведет:

```text
first message
second message
third message
```

Счетчик в примере хранит значение, пока существует объект. В рабочем коде выбирайте номер по файлам, которые уже есть в каталоге, иначе новый запрос перезапишет старые копии.

## Наследование

Класс наследует [Logger](../logger/index.md) и через него реализует интерфейс `Psr\Log\LoggerInterface`.

### Реализация методов базового класса

| Метод | Особенность реализации |
| --- | --- |
| `logMessage(string $level, string $message)` | Защищенный метод. Дописывает сообщение в файл и при необходимости вызывает `rotateLog()` |

### Унаследованные методы

Методы [log](../logger/log.md), [setLevel](../logger/set-level.md), [setFormatter](../logger/set-formatter.md) и методы PSR-3 `error`, `warning`, `info` и другие работают как в классе [Logger](../logger/index.md#методы-класса).

## Смотрите также

- [Logger](../logger/index.md)
- [LoggerFactory](../logger-factory/index.md)
- [Логгеры](../../../../advanced/logger.md)
