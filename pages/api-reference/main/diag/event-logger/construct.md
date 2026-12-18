---
title: Создать логгер журнала событий EventLogger::__construct
description: Конструктор EventLogger задает модуль, тип события и функцию, которая вычисляет поля записи журнала по контексту сообщения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `EventLogger::__construct` создает логгер, который пишет сообщения в журнал событий. Первые два аргумента задают модуль и тип события записи. Третий аргумент — функция, которая вычисляет поля записи для каждого сообщения.

Сигнатура метода в классе `Bitrix\Main\Diag\EventLogger`:

```php
public function __construct(?string $module = null, ?string $auditType = null, ?callable $callback = null)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| module | `string` или `null` | Задает модуль записи — поле `MODULE_ID`, например `main`. По умолчанию — `null`, тогда в журнал попадает `UNKNOWN` |
| auditType | `string` или `null` | Задает тип события — поле `AUDIT_TYPE_ID`, например `MY_MODULE_SYNC_ERROR`. По умолчанию — `null`, тогда в журнал попадает `UNKNOWN` |
| callback | `callable` или `null` | Задает функцию, которая возвращает поля записи. По умолчанию — `null` |

Все параметры необязательные.

## Функция в параметре callback {#callback}

Логгер вызывает функцию перед каждой записью и передает ей два аргумента:

- `array $context` — контекст сообщения с ключом `level`, который содержит уровень сообщения,
- `string $message` — исходное сообщение с метками `{ключ}`, до подстановки значений.

Функция возвращает массив. Ключи массива заменяют поля, которые логгер передает в метод `CEventLog::Add`:

| Ключ | Что заменяет |
| --- | --- |
| `SEVERITY` | Уровень в верхнем регистре. Допустимы значения констант класса `CEventLog` с префиксом `SEVERITY_`, например `SECURITY` из константы `CEventLog::SEVERITY_SECURITY`. Для другого значения в журнал попадает `UNKNOWN` |
| `AUDIT_TYPE_ID` | Тип события из конструктора |
| `MODULE_ID` | Модуль из конструктора |
| `ITEM_ID` | Идентификатор объекта. Без этого ключа в журнал попадает `UNKNOWN` |
| `DESCRIPTION` | Сообщение после подстановки значений |

Если ключа нет в массиве или он равен `null`, логгер берет значение поля из таблицы на странице [EventLogger](index.md#write). Логгер не передает другие ключи массива.

## Особенности

- Конструктор не проверяет модуль и тип события.
- Логгер не вызывает функцию, если сообщение ниже уровня из [setLevel](../logger/set-level.md) или пустое после подстановки значений.

## Примеры

**Пример.** Функция берет идентификатор единицы измерения из контекста и записывает его в поле `ITEM_ID`. Код выводит поля записи. Блок `finally` удаляет записи с типом события из примера ORM-классом `EventLogTable` — у класса `CEventLog` нет метода, который удаляет записи:

```php
<?php
use Bitrix\Main\Diag\EventLogger;
use Bitrix\Main\EventLog\Internal\EventLogTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$auditType = 'DEMO_API_UNIT';

try
{
    $logger = new EventLogger(
        'main',
        $auditType,
        function (array $context, string $message): array
        {
            return [
                'ITEM_ID' => $context['unitId'] ?? '',
                'DESCRIPTION' => $context['level'] . ': ' . $message,
            ];
        }
    );
    $logger->error('Rate {rate} is invalid', ['unitId' => 15, 'rate' => -1]);

    $record = CEventLog::GetList(['ID' => 'DESC'], ['=AUDIT_TYPE_ID' => $auditType])->Fetch();

    foreach (['SEVERITY', 'ITEM_ID', 'DESCRIPTION'] as $field)
    {
        echo $field . ': ' . $record[$field] . PHP_EOL;
    }
}
finally
{
    $rows = EventLogTable::getList([
        'select' => ['ID'],
        'filter' => ['=AUDIT_TYPE_ID' => $auditType],
    ]);
    while ($row = $rows->fetch())
    {
        EventLogTable::delete($row['ID']);
    }
}
```

Код выведет:

```text
SEVERITY: ERROR
ITEM_ID: 15
DESCRIPTION: error: Rate {rate} is invalid
```

Функция получила сообщение до подстановки значений, поэтому метка `{rate}` осталась в описании. Чтобы записать в описание готовую строку, не возвращайте ключ `DESCRIPTION`.

## Смотрите также

- [Logger::log](../logger/log.md)
- [Logger::setLevel](../logger/set-level.md)
- [LoggerFactory::createById](../logger-factory/create-by-id.md)
