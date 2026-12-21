---
title: Parameter — правило автоподстановки аргумента по классу
description: Класс Bitrix\Main\Engine\AutoWire\Parameter создает объект для аргумента действия контроллера с заданным классом. Функция-конструктор получает имя класса и значение параметра запроса.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\AutoWire`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Parameter` — правило автоподстановки аргументов действия контроллера. Правило создает объект для любого аргумента, тип которого — заданный класс или его наследник. Например, действие получает объект записи вместо ее идентификатора. Контроллер возвращает правила из методов [getAutoWiredParameters](../../controller/get-auto-wired-parameters.md) и [getPrimaryAutoWiredParameter](../../controller/get-primary-auto-wired-parameter.md).

Правило состоит из трех частей:

- класс, для аргументов которого правило работает, — [getClassName](get-class-name.md),
- функция-конструктор, которая создает объект, — [getConstructor](get-constructor.md),
- функция, которая строит имя параметра запроса по аргументу действия, — [getExternalNameConstructor](get-external-name-constructor.md). По умолчанию имя — `<имя аргумента>Id`, например `unitId` для аргумента `$unit`.

Функция-конструктор с одним аргументом или без аргументов не читает запрос. Ядро вызывает ее только с именем класса. Так ядро передает в действие, например, объект `CurrentUser`. Функция с двумя и более аргументами получает имя класса и значение параметра запроса.

Подробнее об автоподстановке — в разделе [Автоваринг](../../../../../framework/controllers.md#autowiring) статьи о контроллерах.

## Методы класса

### Создание и применение правила

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает правило | |
| [match](match.md) | Проверяет, подходит ли правило аргументу | |
| [getPriority](get-priority.md) | Возвращает приоритет правила | |
| [captureData](capture-data.md) | Находит значение для функции-конструктора в параметрах запроса | |
| [constructValue](construct-value.md) | Вызывает функцию-конструктор и возвращает объект | |
| [generateExternalName](generate-external-name.md) | Строит имя параметра запроса для аргумента | |

### Свойства правила

| Метод | Описание | С версии |
| --- | --- | --- |
| [getClassName](get-class-name.md) | Возвращает класс правила | |
| [setClassName](set-class-name.md) | Задает класс правила | |
| [getConstructor](get-constructor.md) | Возвращает функцию-конструктор | |
| [setConstructor](set-constructor.md) | Задает функцию-конструктор | |
| [getExternalNameConstructor](get-external-name-constructor.md) | Возвращает функцию, которая строит имя параметра запроса | |
| [setExternalNameConstructor](set-external-name-constructor.md) | Задает функцию, которая строит имя параметра запроса | |

## Как ядро применяет правила

Для каждого аргумента действия, тип которого — класс, ядро:

1. Отбирает правила, для которых [match](match.md) возвращает `true`. В список входят правила контроллера и глобальные правила, которые зарегистрировал метод [Binder::registerGlobalAutoWiredParameter](../binder/register-global-auto-wired-parameter.md).
2. Перебирает их от большего приоритета [getPriority](get-priority.md) к меньшему.
3. Вызывает [captureData](capture-data.md). Если метод не нашел значение, переходит к следующему правилу.
4. Вызывает [constructValue](construct-value.md) и передает результат в действие.

Если функция-конструктор вернула `null`, ядро передает в действие `null` или значение по умолчанию, если аргумент их допускает. Иначе контроллер не выполняет действие и возвращает ошибку `Could not construct parameter {<имя аргумента>}`.

Ядро само регистрирует глобальные правила `Parameter` для классов `PageNavigation`, [JsonPayload](../../json-payload/index.md) и [CurrentUser](../../current-user/index.md), когда обрабатывает AJAX-запрос.

## Наследники

| Класс | Чем отличается |
| --- | --- |
| [ExactParameter](../exact-parameter/index.md) | Работает только для аргумента с заданным именем. Функция-конструктор получает значения параметров запроса по именам своих аргументов |
| `Bitrix\Main\Validation\Engine\AutoWire\ValidationParameter` | Проверяет созданный объект сервисом валидации. Если объект не прошел проверку, выбрасывает `Bitrix\Main\Engine\AutoWire\BinderArgumentException` с ошибками проверки |

## Примеры

**Пример.** Правило создает объект единицы измерения по параметру запроса `unitCode`. Функция из третьего аргумента конструктора строит имя параметра:

```php
<?php
use Bitrix\Main\Engine\AutoWire\Parameter;
use Bitrix\Main\Engine\Controller;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnit
{
    public function __construct(public string $code)
    {
    }
}

final class DemoUnitController extends Controller
{
    public function configureActions()
    {
        return [
            'view' => [
                'prefilters' => [],
            ],
        ];
    }

    public function getAutoWiredParameters()
    {
        return [
            new Parameter(
                DemoUnit::class,
                static function (string $className, string $code): DemoUnit
                {
                    return new $className($code);
                },
                static function (\ReflectionParameter $parameter): string
                {
                    return $parameter->getName() . 'Code';
                }
            ),
        ];
    }

    public function viewAction(DemoUnit $unit): array
    {
        return ['code' => $unit->code];
    }
}

$result = (new DemoUnitController())->run('view', [['unitCode' => 'kg']]);

echo $result['code'];
```

Код выведет `kg`.

## Смотрите также

- [ExactParameter](../exact-parameter/index.md)
- [Controller::getAutoWiredParameters](../../controller/get-auto-wired-parameters.md)
- [Controller::getPrimaryAutoWiredParameter](../../controller/get-primary-auto-wired-parameter.md)
- [Автоваринг](../../../../../framework/controllers.md#autowiring)
