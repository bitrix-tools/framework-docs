---
title: Прервать сборку письма EventMessageThemeCompiler::stop
description: Статический метод EventMessageThemeCompiler::stop бросает StopException, если текущий объект существует. Исключение отменяет отправку письма.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageThemeCompiler::stop` прерывает выполнение почтового шаблона. Его вызывают из тела шаблона или из компонента, когда письмо отправлять не нужно.

Метод бросает `StopException`, и обработчик события не отправляет письмо.

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageThemeCompiler`:

```php
public static function stop()
```

## Возвращаемое значение

Метод не возвращает значение.

## Особенности

Исключение бросается, только если текущий объект существует. Без объекта метод ничего не делает, поэтому вызов вне сборки письма безопасен.

`Event::handleEvent` перехватывает `StopException` и не отправляет письмо.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\Mail\StopException` | Текущий объект существует, то есть письмо собирается |

## Примеры

**Пример.** Код вызывает метод без объекта, затем внутри тела письма и перехватывает исключение:

```php
<?php
use Bitrix\Main\Mail\EventMessageThemeCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

EventMessageThemeCompiler::stop();

echo 'Без объекта метод ничего не делает' . PHP_EOL;

$compiler = EventMessageThemeCompiler::createInstance(
    null,
    '<?php \Bitrix\Main\Mail\EventMessageThemeCompiler::stop(); ?>Заказ принят',
    false
);

try
{
    $compiler->execute();

    echo 'Тело письма выполнено' . PHP_EOL;
}
catch (\Bitrix\Main\Mail\StopException $e)
{
    echo 'Сборка письма остановлена' . PHP_EOL;
}
finally
{
    EventMessageThemeCompiler::unsetInstance();
}
```

Код выведет:

```text
Без объекта метод ничего не делает
Сборка письма остановлена
```

## Смотрите также

- [EventMessageThemeCompiler::includeComponent](include-component.md)
- [EventMessageThemeCompiler::execute](execute.md)
