---
title: Выполнить команду AbstractCommand::run
description: Метод AbstractCommand::run проверяет данные команды, вызывает beforeRun, execute и afterRun и возвращает Result. При ошибках проверки метод выбрасывает CommandValidationException, исключение из execute заменяет на CommandException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AbstractCommand::run` проверяет данные команды, выполняет действие и возвращает результат. Метод объявлен `final`, поэтому наследник меняет поведение команды через защищенные методы.

Сигнатура метода в классе `Bitrix\Main\Command\AbstractCommand`:

```php
final public function run(): Result
```

## Возвращаемое значение

Метод возвращает объект [Result](../../result/index.md) из `execute` или из `beforeRun`, если тот вернул результат.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\Command\Exception\CommandValidationException` | Метод `validate` вернул ошибки. Метод исключения `getValidationErrors` возвращает ошибки |
| `Bitrix\Main\Command\Exception\CommandException` | Метод `execute` выбросил исключение класса `Exception` или его наследника. Сообщение — `Command has unprocessed exception: "<сообщение>". Code: "<код>"`, код исключения — `0` |

## Особенности

Метод выполняет шаги по порядку.

1. Вызывает `validate`. Если в результате есть ошибки, выбрасывает `CommandValidationException`.
2. Вызывает `beforeRun`. Если тот вернул объект `Result`, возвращает его — и успешный, и с ошибками. В этом случае метод не вызывает `execute` и `afterRun`.
3. Вызывает `execute` и заменяет исключение `Exception` на `CommandException`. Метод `getPrevious` возвращает исходное исключение, свойство `command` — объект команды.
4. Вызывает `afterRun` и возвращает результат `execute`.

Метод не перехватывает ошибки PHP класса `Error`, например `TypeError`, — они выходят из `run` как есть. Исключения из `validate`, `beforeRun` и `afterRun` метод тоже не заменяет.

Ошибки в объекте `Result` не вызывают исключения. Если `execute` вернул результат с ошибками, `run` вызывает `afterRun` и возвращает этот результат.

## Примеры

**Пример.** Команда `DemoImportRateCommand` проверяет курс в `beforeRun`, а для отрицательного курса выбрасывает исключение в `execute`. Код выполняет команду с тремя значениями:

```php
<?php
use Bitrix\Main\Command\AbstractCommand;
use Bitrix\Main\Command\Exception\CommandException;
use Bitrix\Main\Error;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoImportRateCommand extends AbstractCommand
{
    public function __construct(public readonly float $rate)
    {
    }

    protected function beforeRun(): ?Result
    {
        if ($this->rate === 0.0)
        {
            return (new Result())->addError(new Error('Rate is empty', 'EMPTY_RATE'));
        }

        return null;
    }

    protected function execute(): Result
    {
        if ($this->rate < 0)
        {
            throw new \RuntimeException('Rate is negative', 7);
        }

        return (new Result())->setData(['rate' => $this->rate]);
    }
}

echo (new DemoImportRateCommand(1.5))->run()->getData()['rate'] . "\n";

echo (new DemoImportRateCommand(0))->run()->getErrors()[0]->getCode() . "\n";

try
{
    (new DemoImportRateCommand(-1))->run();
}
catch (CommandException $exception)
{
    echo $exception->getMessage() . "\n";
    echo get_class($exception->getPrevious()) . ' ' . $exception->command->rate;
}
```

Код выведет:

```text
1.5
EMPTY_RATE
Command has unprocessed exception: "Rate is negative". Code: "7"
RuntimeException -1
```

## Смотрите также

- [AbstractCommand — как объявить свою команду](index.md#extend)
- [Result](../../result/index.md)
