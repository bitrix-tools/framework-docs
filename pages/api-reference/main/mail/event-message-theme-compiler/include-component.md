---
title: Подключить компонент письма EventMessageThemeCompiler::includeComponent
description: Статический метод EventMessageThemeCompiler::includeComponent подключает компонент из тела письма. Компонент получает сайт, язык и шаблон сайта текущего объекта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageThemeCompiler::includeComponent` подключает компонент из тела почтового шаблона. Перед выполнением компонента метод передает ему сайт, язык и шаблон сайта текущего письма.

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageThemeCompiler`:

```php
public static function includeComponent($componentName, $componentTemplate, $arParams = array(), $parentComponent = null, $arFunctionParams = array())
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| componentName\* | `string` | Имя компонента в формате `пространство:имя` |
| componentTemplate\* | `string` | Шаблон компонента. Пустая строка означает шаблон `.default` |
| arParams | `array` | Параметры компонента. По умолчанию — пустой массив |
| parentComponent | `object`, `null` | Родительский компонент для вложенного вызова. Значение, которое не является компонентом, заменяется на `null`. По умолчанию — `null` |
| arFunctionParams | `array` | Служебные параметры подключения. Ключ `ACTIVE_COMPONENT` со значением `N` отключает выполнение компонента. По умолчанию — пустой массив |

## Возвращаемое значение

Метод возвращает результат выполнения компонента. Если из имени компонента не получается путь, метод возвращает `false`. Если компонент отключен параметром `ACTIVE_COMPONENT` или не инициализировался, метод возвращает `null`.

## Особенности

Компонент получает сайт, язык и шаблон сайта текущего объекта. Их берут методами [getSiteId](get-site-id.md), [getLanguageId](get-language-id.md) и [getSiteTemplateId](get-site-template-id.md), поэтому объект должен быть создан методом [createInstance](create-instance.md).

Исключение `StopException` из компонента метод пробрасывает дальше, перед этим сбрасывая кеш результата компонента.

Правила подключения компонентов в письме описаны в статье [Почта](../../../../cms-basics/mail.md#mail-components).

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ObjectNotFoundException` | Текущий объект не создан, а компонент активен. Исключение бросает [getInstance](get-instance.md) |
| `\Bitrix\Main\Mail\StopException` | Код компонента вызвал [stop](stop.md). Исключение пробрасывается вызывающему коду |

## Примеры

**Пример.** Код создает компонент в пространстве `demo`, подключает его из письма и удаляет созданные файлы:

```php
<?php
use Bitrix\Main\Mail\EventMessageThemeCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$componentDir = $_SERVER['DOCUMENT_ROOT'] . '/local/components/demo/mail.demo';

mkdir($componentDir, BX_DIR_PERMISSIONS, true);

file_put_contents($componentDir . '/.description.php', <<<'PHP'
<?php
$arComponentDescription = [
    'NAME' => 'Демонстрационный компонент письма',
    'DESCRIPTION' => 'Выводит номер заказа',
];
PHP);

file_put_contents($componentDir . '/component.php', <<<'PHP'
<?php
if (!defined('B_PROLOG_INCLUDED') || B_PROLOG_INCLUDED !== true)
{
    die();
}

echo '<p>Заказ №' . htmlspecialcharsbx($arParams['ORDER_ID']) . '</p>';
PHP);

$compiler = EventMessageThemeCompiler::createInstance(null, '<p>Тело письма</p>', false);
$compiler->setSiteId('s1');
$compiler->setLanguageId('ru');

try
{
    $result = EventMessageThemeCompiler::includeComponent(
        'demo:mail.demo',
        '',
        ['ORDER_ID' => '42']
    );

    echo PHP_EOL;
    var_dump($result);
}
finally
{
    EventMessageThemeCompiler::unsetInstance();

    unlink($componentDir . '/component.php');
    unlink($componentDir . '/.description.php');
    rmdir($componentDir);
    rmdir(dirname($componentDir));
}
```

Код выведет:

```text
<p>Заказ №42</p>
int(1)
```

## Смотрите также

- [EventMessageThemeCompiler::stop](stop.md)
- [EventMessageThemeCompiler::getSiteId](get-site-id.md)
- [Статья «Почта»](../../../../cms-basics/mail.md#mail-components)
