---
title: Выполнить команду CommandInterface::run
description: Метод CommandInterface::run выполняет команду и возвращает объект Result. Реализация может выбросить исключения CommandException и CommandValidationException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CommandInterface::run` выполняет команду и возвращает результат. Интерфейс задает только сигнатуру, поведение определяет класс, который его реализует.

Сигнатура метода в интерфейсе `Bitrix\Main\Command\CommandInterface`:

```php
public function run(): Result;
```

## Возвращаемое значение

Метод возвращает объект [Result](../../result/index.md). Реализация записывает данные результата методом `setData`, ошибки — методом `addError`.

## Исключения

Интерфейс предусматривает два исключения. Выбрасывает ли их метод, зависит от реализации.

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\Command\Exception\CommandValidationException` | Данные команды не прошли проверку. Так поступает реализация [AbstractCommand::run](../abstract-command/run.md) |
| `Bitrix\Main\Command\Exception\CommandException` | Действие команды завершилось исключением. Так поступает реализация [AbstractCommand::run](../abstract-command/run.md) |

## Примеры

**Пример.** Класс `DemoSetStatusCommand` реализует интерфейс напрямую, без проверки атрибутами. Метод `run` возвращает ошибку для неизвестного статуса и данные для известного:

```php
<?php
use Bitrix\Main\Command\CommandInterface;
use Bitrix\Main\Error;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoSetStatusCommand implements CommandInterface
{
    private const STATUSES = ['draft', 'review', 'published'];

    public function __construct(private readonly string $status)
    {
    }

    public function run(): Result
    {
        $result = new Result();

        if (!in_array($this->status, self::STATUSES, true))
        {
            return $result->addError(new Error('Unknown status', 'UNKNOWN_STATUS'));
        }

        return $result->setData(['status' => $this->status]);
    }
}

function runCommand(CommandInterface $command): void
{
    $result = $command->run();
    echo $result->isSuccess()
        ? $result->getData()['status'] . "\n"
        : $result->getErrors()[0]->getCode() . "\n";
}

runCommand(new DemoSetStatusCommand('review'));
runCommand(new DemoSetStatusCommand('archived'));
```

Код выведет:

```text
review
UNKNOWN_STATUS
```

## Смотрите также

- [AbstractCommand::run](../abstract-command/run.md)
- [Result](../../result/index.md)
