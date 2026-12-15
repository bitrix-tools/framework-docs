---
title: ExactParameter — правило автоподстановки для аргумента с заданным именем
description: Класс Bitrix\Main\Engine\AutoWire\ExactParameter создает объект для аргумента действия контроллера с заданным классом и именем. Ядро берет значения для функции-конструктора из параметров запроса по именам аргументов функции.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\AutoWire`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `ExactParameter` — правило автоподстановки аргументов действия контроллера. Правило создает объект для аргумента, у которого совпадают и класс, и имя. Например, действие получает объект записи вместо ее идентификатора. Контроллер возвращает правила из методов [getAutoWiredParameters](../../controller/get-auto-wired-parameters.md) и [getPrimaryAutoWiredParameter](../../controller/get-primary-auto-wired-parameter.md).

Класс отличается от родителя [Parameter](../parameter/index.md) в трех местах:

- правило срабатывает только для аргумента с именем из конструктора, а `Parameter` — для любого аргумента нужного класса,
- функция-конструктор получает значения из запроса по именам своих аргументов, а у `Parameter` функция получает одно значение по имени, по умолчанию `<имя аргумента>Id`,
- приоритет правила на единицу выше, чем у `Parameter` с такой же функцией, поэтому контроллер проверяет его для своего аргумента раньше.

Подробнее об автоподстановке — в разделе [Автоваринг](../../../../../framework/controllers.md#autowiring) статьи о контроллерах.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getParameterName](get-parameter-name.md) | Возвращает имя аргумента, для которого работает правило | |

## Как правило создает объект

Конструктор правила принимает функцию, которая создает объект. Ядро передает в функцию значения по именам ее аргументов:

- аргумент `$className` получает имя класса из типа аргумента действия,
- остальные аргументы скалярных типов получают значения параметров запроса с такими же именами, например аргумент `int $id` получает значение параметра `id`.

Ядро подставляет аргументы с типом-классом по правилам автоподстановки.

Ядро ищет в параметрах запроса и аргумент функции с другим именем вместо `$className`. Контроллер не выполняет действие и возвращает ошибку `Could not find value for parameter {<имя>}`, если одновременно:

- параметра нет в запросе,
- у аргумента действия нет значения по умолчанию,
- сервис-локатор не может создать объект класса.

Если функция принимает один аргумент, ядро не ищет значения и вызывает функцию без аргументов. Если этот аргумент обязательный, PHP выбрасывает `ArgumentCountError`, и контроллер возвращает ошибку `Internal server error.`. Контроллер показывает текст исключения только в режиме отладки. Задайте единственному аргументу значение по умолчанию или используйте функцию с двумя аргументами.

Если функция вернула `null`, ядро передает в действие `null` или значение по умолчанию, если аргумент их допускает. Иначе ядро выбрасывает `Bitrix\Main\Engine\AutoWire\BinderArgumentException` с сообщением `Could not construct parameter {<имя аргумента>}`. Контроллер перехватывает исключение, не выполняет действие и возвращает ошибку с этим текстом.

## Наследование

Класс наследует [Parameter](../parameter/index.md).

### Реализация методов базового класса

| Метод | Особенность реализации |
| --- | --- |
| `__construct(string $className, string $parameterName, \Closure $constructor)` | Принимает имя аргумента вторым параметром. Выбрасывает `Bitrix\Main\Engine\AutoWire\BinderArgumentException`, если функция не принимает аргументов |
| `match` | Возвращает `true`, только если класс аргумента подходит правилу и имя аргумента совпадает с [getParameterName](get-parameter-name.md) |
| `captureData` | Подбирает аргументы функции по их именам из параметров запроса. Передает имя класса под именем `className`. Если функция принимает один аргумент, возвращает пустой результат |
| `constructValue` | Вызывает функцию с аргументами, которые подобрал `captureData`. В отличие от родителя, не добавляет имя класса первым аргументом |
| `getPriority` | Возвращает приоритет родителя плюс один — `2` для функции с одним аргументом, `3` для функции с двумя и более аргументами |

### Унаследованные методы

Методы [getClassName](../parameter/get-class-name.md), [setClassName](../parameter/set-class-name.md), [getConstructor](../parameter/get-constructor.md), [setConstructor](../parameter/set-constructor.md), [getExternalNameConstructor](../parameter/get-external-name-constructor.md), [setExternalNameConstructor](../parameter/set-external-name-constructor.md) и [generateExternalName](../parameter/generate-external-name.md) работают как в классе [Parameter](../parameter/index.md).

## Примеры

**Пример.** Правило создает объект единицы измерения для аргумента `$unit` действия `view`. Функция принимает идентификатор из параметра запроса `id`:

```php
<?php
use Bitrix\Main\Engine\AutoWire\ExactParameter;
use Bitrix\Main\Engine\Controller;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnit
{
    public function __construct(public int $id, public string $code)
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
            new ExactParameter(
                DemoUnit::class,
                'unit',
                static function (string $className, int $id): ?DemoUnit
                {
                    return $id > 0 ? new $className($id, 'kg') : null;
                }
            ),
        ];
    }

    public function viewAction(DemoUnit $unit): array
    {
        return ['id' => $unit->id, 'code' => $unit->code];
    }
}

$controller = new DemoUnitController();
$result = $controller->run('view', [['id' => 5]]);

echo $result['id'] . ' ' . $result['code'];
```

Код выведет `5 kg`.

## Смотрите также

- [Controller::getAutoWiredParameters](../../controller/get-auto-wired-parameters.md)
- [Controller::getPrimaryAutoWiredParameter](../../controller/get-primary-auto-wired-parameter.md)
- [Автоваринг](../../../../../framework/controllers.md#autowiring)
