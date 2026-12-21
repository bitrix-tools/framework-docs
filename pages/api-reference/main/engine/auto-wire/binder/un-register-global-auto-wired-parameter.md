---
title: Удалить глобальное правило автоподстановки Binder::unRegisterGlobalAutoWiredParameter
description: Метод Binder::unRegisterGlobalAutoWiredParameter удаляет правило автоподстановки, которое зарегистрировал registerGlobalAutoWiredParameter.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Binder::unRegisterGlobalAutoWiredParameter` удаляет глобальное правило автоподстановки. После вызова объекты `Binder` больше не применяют это правило.

Сигнатура метода в классе `Bitrix\Main\Engine\AutoWire\Binder`:

```php
public static function unRegisterGlobalAutoWiredParameter(Parameter $parameter): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| parameter\* | [Parameter](../parameter/index.md) | Задает правило — тот же объект, который передали в [registerGlobalAutoWiredParameter](register-global-auto-wired-parameter.md) |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод ищет правило по объекту, а не по классу. Если передать другой объект `Parameter` с теми же классом и функцией, метод не удаляет правило.
- Если правило не зарегистрировано, метод ничего не делает и не выбрасывает исключение.
- Код приложения не может удалить правила ядра для `PageNavigation`, `JsonPayload` и `CurrentUser`, потому что ядро не отдает их объекты.

## Примеры

**Пример.** Код регистрирует правило, вызывает функцию, удаляет правило и вызывает функцию еще раз:

```php
<?php
use Bitrix\Main\Engine\AutoWire\Binder;
use Bitrix\Main\Engine\AutoWire\Parameter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnit
{
    public function __construct(public string $code = 'default')
    {
    }
}

$demoFunction = static function (DemoUnit $unit): string
{
    return $unit->code;
};

$rule = new Parameter(DemoUnit::class, static fn(string $className) => new $className('kg'));

Binder::registerGlobalAutoWiredParameter($rule);
try
{
    echo Binder::buildForFunction($demoFunction)->invoke() . ' ';
}
finally
{
    Binder::unRegisterGlobalAutoWiredParameter($rule);
}

echo Binder::buildForFunction($demoFunction)->invoke();
```

Код выведет `kg default`.

После удаления правила сервис-локатор создал объект `DemoUnit` со значением `code` по умолчанию.

## Смотрите также

- [Binder::registerGlobalAutoWiredParameter](register-global-auto-wired-parameter.md)
