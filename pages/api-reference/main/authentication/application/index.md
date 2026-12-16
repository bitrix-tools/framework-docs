---
title: Application — приложение для паролей приложений
description: Класс Bitrix\Main\Authentication\Application — базовый класс приложения, для которого пользователь создает пароль приложения. Наследник задает адреса, которые открываются при входе по такому паролю.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Authentication`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Application` — родитель приложений, для которых пользователь создает пароли приложений. Пароль приложения дает внешней программе вход под пользователем, например календарю по протоколу CalDAV или почтовому клиенту. Пароли хранит ORM-класс [ApplicationPasswordTable](../application-password-table/index.md).

Наследник класса ограничивает адреса, которые открываются при входе по паролю приложения. Ядро проверяет адрес на каждом хите методом [ApplicationManager::checkScope](../application-manager/check-scope.md). Тот создает объект приложения и вызывает его метод [checkScope](check-scope.md).

Класс не используют напрямую. У базового класса список адресов пуст, и метод [checkScope](check-scope.md) всегда возвращает `false`. Свое приложение — наследник класса, как в разделе [Как добавить свое приложение](#extend).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [checkScope](check-scope.md) | Проверяет, что текущий запрос открывает разрешенный адрес | |

## Как добавить свое приложение {#extend}

Наследник задает разрешенные адреса в защищенном свойстве `$validUrls` — массиве строк. Метод [checkScope](check-scope.md) сравнивает с ними начало пути к исполняемому файлу запроса. Свойство заполняют в объявлении класса или в конструкторе, если адреса зависят от сайта, например от константы `SITE_DIR`.

Защищенный метод `isCheckRequestUri` возвращает `false`. Наследник переопределяет его и возвращает `true`, чтобы метод [checkScope](check-scope.md) сравнивал адреса и с адресом запроса, а не только с путем к файлу. Тогда запрос `/pub/report/` проходит проверку по адресу `/pub/`, даже если запрос обрабатывает другой файл.

Приложение регистрируют обработчиком события `OnApplicationsBuildList` модуля `main`. Обработчик возвращает массив с описанием приложения. Ключи массива перечислены на странице [ApplicationManager::getApplications](../application-manager/get-applications.md). Ядро создает объект приложения без аргументов, поэтому у конструктора наследника не должно быть обязательных параметров.

**Пример.** Приложение `demo_reports` разрешает адреса из папки `/local/tools/auth-app/`. Код регистрирует обработчик события на время хита и проверяет приложение:

```php
<?php
use Bitrix\Main\Authentication\Application;
use Bitrix\Main\Authentication\ApplicationManager;
use Bitrix\Main\EventManager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoReportApplication extends Application
{
    protected $validUrls = [
        '/local/tools/auth-app/',
    ];

    public static function onApplicationsBuildList(): array
    {
        return [
            'ID' => 'demo_reports',
            'NAME' => 'Report export',
            'DESCRIPTION' => 'Password for the report export client',
            'SORT' => 500,
            'CLASS' => DemoReportApplication::class,
        ];
    }
}

EventManager::getInstance()->addEventHandler(
    'main',
    'OnApplicationsBuildList',
    [DemoReportApplication::class, 'onApplicationsBuildList']
);

$manager = ApplicationManager::getInstance();

var_dump($manager->checkScope('demo_reports'));
```

Файл `/local/tools/auth-app/index.php` с этим кодом выведет:

```text
bool(true)
```

В модуле обработчик регистрируют при установке методом `EventManager::registerEventHandler`. Тогда ядро видит приложение на любом хите, в том числе при входе по паролю приложения.

## Смотрите также

- [ApplicationManager](../application-manager/index.md)
- [ApplicationPasswordTable](../application-password-table/index.md)
- [Context::getApplicationId](../context/get-application-id.md)
