---
title: ValidationService — проверка данных по атрибутам
description: Класс Bitrix\Main\Validation\ValidationService проверяет объекты и параметры функций по атрибутам валидации и возвращает ValidationResult с ошибками.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Validation`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `ValidationService` — сервис, который проверяет данные по атрибутам валидации. Атрибуты из пространства имен `Bitrix\Main\Validation\Rule`, например `NotEmpty` и `PositiveNumber`, задают правила проверки. Атрибут сам не запускает проверку, это делает сервис.

Метод [validate](validate.md) проверяет объект, например DTO с данными формы. Метод [validateParameter](validate-parameter.md) проверяет значение одного параметра функции или метода.

Список атрибутов и правила для своих атрибутов описаны в статье [Валидация](../../../../framework/validation.md).

Класс финальный (`final`) — наследовать его нельзя.

## Как получить сервис

Главный модуль регистрирует сервис в [ServiceLocator](../../di/service-locator/index.md) под кодом `main.validation.service`:

```php
$validationService = ServiceLocator::getInstance()->get('main.validation.service');
```

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [validate](validate.md) | Проверяет объект по атрибутам его свойств и класса | |
| [validateParameter](validate-parameter.md) | Проверяет значение по атрибутам параметра | |

Оба метода возвращают объект `Bitrix\Main\Validation\ValidationResult`. Он наследует [Result](../../result/index.md) и не добавляет своих методов.

## Как сервис обходит объект {#traversal}

Сервис проверяет объект в таком порядке:

1. Сервис перебирает свойства объекта, в том числе закрытые и статические.
2. Если свойство не инициализировано, сервис проверяет его тип:
   - если тип не допускает `null`, сервис добавляет ошибку, даже если у свойства нет атрибутов,
   - если типа нет или он допускает `null`, сервис пропускает свойство.
3. У инициализированного свойства сервис проверяет сначала атрибут `Validatable`, потом остальные атрибуты. Атрибут `Validatable` запускает такую же проверку вложенного объекта, а `Validatable(iterable: true)` — каждого объекта в массиве.
4. После всех свойств сервис проверяет атрибуты класса, даже если в свойствах уже есть ошибки.

Сервис проверяет унаследованные свойства с видимостью `public` и `protected`. Атрибуты родительского класса и его закрытые свойства остаются без проверки.

## Группы проверки {#groups}

Группа позволяет проверить один и тот же объект по разным правилам, например при создании и при изменении. Группы атрибута задайте в его параметре `groups`, а нужную группу передайте вторым аргументом метода [validate](validate.md).

| Группа в вызове `validate` | Какие атрибуты проверяет сервис |
| --- | --- |
| Не передали | Все атрибуты, в том числе атрибуты с группами |
| Передали | Атрибуты этой группы и атрибуты без групп |

Группы не влияют на атрибут `Validatable` и на ошибку о неинициализированном свойстве. Сервис проверяет вложенные объекты с той же группой.

## Коды ошибок {#codes}

Код ошибки показывает путь к свойству или объекту, который не прошел проверку. Вид кода зависит от источника ошибки:

- свойство проверяемого объекта — имя свойства, например `weight`,
- свойство вложенного объекта — путь через точку, например `unit.code`,
- свойство объекта из массива — путь с ключом элемента, например `units.1.code`,
- атрибут класса проверяемого объекта — `0`,
- атрибут класса вложенного объекта — путь к самому объекту, например `unit` или `units.1`.

Если атрибут класса нашел ошибку в элементе массива с ключом `0`, код не содержит ключ. Сервис вернет `units` вместо `units.0`. Коды ошибок в свойствах этого элемента содержат ключ, например `units.0.code`.

**Пример.** Код проверяет DTO с вложенным объектом и выводит коды и тексты ошибок:

```php
<?php
use Bitrix\Main\DI\ServiceLocator;
use Bitrix\Main\Validation\Rule\NotEmpty;
use Bitrix\Main\Validation\Rule\PositiveNumber;
use Bitrix\Main\Validation\Rule\Recursive\Validatable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnit
{
    public function __construct(
        #[NotEmpty(errorMessage: 'Укажите код')]
        public readonly string $code,
    )
    {
    }
}

class DemoProduct
{
    public function __construct(
        #[PositiveNumber(errorMessage: 'Вес должен быть больше нуля')]
        public readonly int $weight,
        #[Validatable]
        public readonly DemoUnit $unit,
    )
    {
    }
}

$validationService = ServiceLocator::getInstance()->get('main.validation.service');
$result = $validationService->validate(new DemoProduct(0, new DemoUnit('')));

foreach ($result->getErrors() as $error)
{
    echo $error->getCode() . ' — ' . $error->getMessage() . PHP_EOL;
}
```

Код выведет:

```text
weight — Вес должен быть больше нуля
unit.code — Укажите код
```

## Смотрите также

- [Валидация](../../../../framework/validation.md)
- [ValidationError](../validation-error/index.md)
- [ServiceLocator](../../di/service-locator/index.md)
- [AbstractCommand](../../command/abstract-command/index.md)
- [Result](../../result/index.md)
