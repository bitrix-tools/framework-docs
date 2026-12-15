---
title: AbstractCommand — базовый класс команды
description: Абстрактный класс Bitrix\Main\Command\AbstractCommand — основа команд, которые проверяют свои данные атрибутами валидации, выполняют действие и возвращают Result. Класс заменяет исключение из действия на CommandException.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Command`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `AbstractCommand` — основа команды, то есть объекта, который хранит данные операции и выполняет ее. Команда получает данные в конструкторе, а атрибуты валидации на свойствах задают правила проверки. Метод [run](run.md) проверяет данные, выполняет действие и возвращает `Bitrix\Main\Result`. Например, на этом классе построены команды модуля `biconnector` в пространстве имен `Bitrix\BIConnector\Public\Command`.

Класс не связан с консольными командами `bitrix.php`. Консольная команда наследует `Symfony\Component\Console\Command\Command`, подробнее — в статье [Консольные команды](../../../../framework/console-commands.md).

Класс реализует интерфейс `Bitrix\Main\Command\CommandInterface`. Интерфейс требует один метод `run(): Result`.

## Как объявить свою команду {#extend}

Наследник реализует защищенный абстрактный метод `execute(): Result`. Остальные защищенные методы переопределять не обязательно.

| Метод | Назначение |
| --- | --- |
| `execute(): Result` | Выполняет действие команды и возвращает результат. Метод абстрактный |
| `validate(): ValidationResult` | Проверяет команду. По умолчанию передает объект команды сервису [ValidationService](../../validation/validation-service/index.md) из [ServiceLocator](../../di/service-locator/index.md). Сервис проверяет атрибуты валидации на свойствах и на классе |
| `beforeRun(): ?Result` | Срабатывает перед действием. Если метод вернул объект `Result`, [run](run.md) возвращает его и не вызывает `execute`. По умолчанию возвращает `null` |
| `afterRun(): void` | Срабатывает после `execute`, если тот не выбросил исключение, — в том числе когда результат содержит ошибки. По умолчанию ничего не делает |

Метод [run](run.md) объявлен `final`, наследник его не переопределяет.

**Пример.** Команда `DemoAddUnitCommand` принимает код и вес единицы измерения. Атрибуты `NotEmpty` и `PositiveNumber` проверяют свойства, объявленные в конструкторе. Метод `execute` возвращает данные в результате:

```php
<?php
use Bitrix\Main\Command\AbstractCommand;
use Bitrix\Main\Command\Exception\CommandValidationException;
use Bitrix\Main\Result;
use Bitrix\Main\Validation\Rule\NotEmpty;
use Bitrix\Main\Validation\Rule\PositiveNumber;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoAddUnitCommand extends AbstractCommand
{
    public function __construct(
        #[NotEmpty]
        public readonly string $code,
        #[PositiveNumber]
        public readonly int $weight,
    )
    {
    }

    protected function execute(): Result
    {
        return (new Result())->setData(['code' => $this->code, 'weight' => $this->weight]);
    }
}

$result = (new DemoAddUnitCommand('kg', 1000))->run();
echo $result->getData()['code'] . ' ' . $result->getData()['weight'] . "\n";

try
{
    (new DemoAddUnitCommand('', 0))->run();
}
catch (CommandValidationException $exception)
{
    foreach ($exception->getValidationErrors() as $error)
    {
        echo $error->getCode() . "\n";
    }
}
```

Код выведет:

```text
kg 1000
code
weight
```

Код ошибки проверки — имя свойства, текст ошибки зависит от языка сайта.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [run](run.md) | Проверяет данные и выполняет команду | |

## Исключения команды

Классы исключений находятся в пространстве имен `Bitrix\Main\Command\Exception`.

| Исключение | Родитель | Когда возникает |
| --- | --- | --- |
| `CommandValidationException` | `Bitrix\Main\Validation\ValidationException` | Команда не прошла проверку. Сообщение — `Command has validation errors`. Метод `getValidationErrors` возвращает ошибки проверки |
| `CommandException` | `Bitrix\Main\SystemException` | Метод `execute` выбросил исключение `Exception`. Свойство `command` хранит объект команды, метод `getPrevious` возвращает исходное исключение |

Оба исключения наследуют `Bitrix\Main\SystemException`.

## Наследование

Класс не наследует другие классы и реализует интерфейс `Bitrix\Main\Command\CommandInterface`.

## Смотрите также

- [Result](../../result/index.md)
- [Валидация](../../../../framework/validation.md)
