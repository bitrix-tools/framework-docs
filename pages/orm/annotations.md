---
title: Аннотации классов
description: 'Аннотации ORM-классов в Bitrix Framework: подсказки IDE для методов объектов и коллекций, классы EO_*, запуск команды orm:annotate, выбор модулей и файла результата, очистка аннотаций.'
---

Большинство методов объекта и коллекции в ORM — виртуальные. В коде класса их нет, вызов обрабатывает магический метод `__call`. Поэтому IDE не видит, например, метод `getTitle()` поля `TITLE`.

Аннотации описывают виртуальные методы в формате phpDoc, и IDE показывает для них подсказки. Для большинства модулей ядра аннотации уже есть в поставке. Для своих ORM-классов их создает консольная команда `orm:annotate`. По умолчанию она сохраняет результат в файл `/bitrix/modules/orm_annotations.php`.

## Аннотации ORM-классов ядра

Аннотации ORM-классов модуля ядра находятся в файле `/bitrix/modules/<id>/meta/orm.php`, где `<id>` — идентификатор модуля. Файл содержит объявления классов с блоками phpDoc. Он нужен только IDE, ядро его не подключает.

**Пример.** Фрагмент файла `/bitrix/modules/main/meta/orm.php` описывает класс `EO_User`.

```php
/* ORMENTITYANNOTATION:Bitrix\Main\UserTable:main/lib/UserTable.php */
namespace Bitrix\Main {
    /**
     * EO_User
     * @see \Bitrix\Main\UserTable
     *
     * Custom methods:
     * ---------------
     *
     * @method \int getId()
     * @method \Bitrix\Main\EO_User setId(\int|\Bitrix\Main\DB\SqlExpression $id)
     * ...
     *
     * Common methods:
     * ---------------
     *
     * @property-read \Bitrix\Main\ORM\Entity $entity
     * ...
     * @method mixed get($fieldName)
     * ...
     */
    class EO_User extends \Bitrix\Main\ORM\Objectify\EntityObject
    {
        /* @var \Bitrix\Main\UserTable */
        static public $dataClass = '\Bitrix\Main\UserTable';
        /**
         * @param bool|array $setDefaultValues
         */
        public function __construct($setDefaultValues = true) {}
    }
}
```

Класс `EO_User` наследует [`EntityObject`](../api-reference/main/orm/objectify/entity-object/index.md). Метод `fetchObject()` таблицы `UserTable` возвращает объекты этого класса.

### Имена классов EO_* {#eo-classes}

Имя класса `EO_*` состоит из префикса `EO_` и имени класса таблицы без окончания `Table`. Пространство имен совпадает с пространством имен таблицы. Например, для `SomePartner\MyBooksCatalog\BookTable` класс объекта называется `SomePartner\MyBooksCatalog\EO_Book`.

Для каждой таблицы аннотации описывают пять классов. На примере `UserTable`:

-  `EO_User` — объект, одна запись таблицы,

-  `EO_User_Collection` — коллекция объектов,

-  `EO_User_Query` — запрос, который возвращает `UserTable::query()`,

-  `EO_User_Result` — результат выборки,

-  `EO_User_Entity` — описание сущности, которое возвращает `UserTable::getEntity()`.

Классы объекта и коллекции ORM создает сама при первом обращении, запускать `orm:annotate` для этого не нужно. Используйте их в типах аргументов и возвращаемых значений. Если таблица возвращает [свой класс объекта](./objects.md#kak-sozdat-svoj-klass) или [свой класс коллекции](./collections.md#custom-class), указывайте в типах его.

**Пример.** Метод `getName()` принимает объект пользователя и возвращает имя в формате сайта. Метод `CUser::FormatName()` по умолчанию экранирует результат для HTML.

```php
use Bitrix\Main\EO_User;

class MyClass
{
    // $user — объект из выборки UserTable с полями NAME, LAST_NAME и SECOND_NAME
    public function getName(EO_User $user): string
    {
        return CUser::FormatName(
            CSite::GetNameFormat(),
            [
                'NAME' => $user->getName(),
                'LAST_NAME' => $user->getLastName(),
                'SECOND_NAME' => $user->getSecondName(),
            ],
        );
    }
    // ...
}
```

Классы `EO_*_Query`, `EO_*_Result` и `EO_*_Entity` существуют только в файлах аннотаций. Во время выполнения методы таблицы возвращают объекты [`Query`](../api-reference/main/orm/query/query/index.md), [`Result`](../api-reference/main/orm/query/result/index.md) и [`Entity`](../api-reference/main/orm/entity/index.md) из ядра. Указывайте эти классы `EO_*` только в phpDoc. Если записать их в тип аргумента, вызов завершится ошибкой `TypeError`.

**Пример.** Тип аргумента задает класс ядра, а phpDoc уточняет его для IDE.

```php
use Bitrix\Main\EO_User_Collection;
use Bitrix\Main\EO_User_Query;
use Bitrix\Main\ORM\Query\Query;

class UserFinder
{
    /**
     * @param EO_User_Query $query Запрос из UserTable::query()
     */
    public function findActive(Query $query): EO_User_Collection
    {
        return $query
            ->setSelect(['ID', 'NAME'])
            ->where('ACTIVE', true)
            ->setLimit(10)
            ->fetchCollection()
        ;
    }
}
```

## Аннотации для классов таблиц

Команда `orm:annotate` записывает в файл аннотаций заглушку класса таблицы с phpDoc-блоком. Исходный файл класса таблицы команда не изменяет.

**Пример.** Заглушка `UserTable` описывает типы результатов статических методов.

```php
namespace Bitrix\Main {
    /**
     * @method static EO_User_Query query()
     * @method static EO_User_Result getByPrimary($primary, array $parameters = [])
     * @method static EO_User_Result getById($id)
     * @method static EO_User_Result getList(array $parameters = [])
     * @method static EO_User_Entity getEntity()
     * @method static \Bitrix\Main\EO_User createObject($setDefaultValues = true)
     * @method static \Bitrix\Main\EO_User_Collection createCollection()
     * @method static \Bitrix\Main\EO_User wakeUpObject($row)
     * @method static \Bitrix\Main\EO_User_Collection wakeUpCollection($rows)
     */
    class UserTable extends \Bitrix\Main\ORM\Data\DataManager {}
}
```

Эти аннотации позволяют IDE подсказывать методы для работы с сущностью: построение запросов, получение данных, создание объектов и коллекций.

## Создать аннотации

Для запуска `bitrix.php` настройте [Composer](../get-started/composer.md) и установите зависимости проекта, включая Symfony Console. Подробнее в разделе [Запустить команду](../framework/console-commands.md#zapustit-komandu).

Чтобы создать аннотации для установленного модуля `vendor.module` из `/local/modules/`, перейдите в папку `/bitrix/` проекта и выполните команду `orm:annotate`.

```bash prompt="$"
$ cd bitrix
$ php bitrix.php orm:annotate -m vendor.module
```

После записи команда выводит путь к файлу в строке `Map has been saved to`, а число найденных классов — в строке `Found entities`. Если `Found entities` равно нулю, проверьте, что модуль установлен, его идентификатор указан верно, а файлы классов подключаются без ошибок.

### Как работает команда

Команда собирает классы выбранных модулей из трех источников:

-  **Свои модули.** Команда подключает PHP-файлы из папок `/local/modules/<id>/lib` и `/local/modules/<id>/dev/lib`. Аннотации получает каждый неабстрактный наследник [`Bitrix\Main\ORM\Data\DataManager`](../api-reference/main/orm/data/data-manager/index.md), имя которого заканчивается на `Table`.

-  **Пользовательские поля модулей ядра.** Команда читает список классов из файла `/bitrix/modules/<id>/meta/ormuf.php` и описывает только их пользовательские поля.

-  **Динамические классы.** Команда отправляет событие `onVirtualClassBuildList` модуля `main`, и обработчики создают классы в памяти. Так модуль `iblock` добавляет классы инфоблоков с символьным кодом API. Пример запуска для инфоблоков смотрите в разделе [Символьные коды](../modules/iblocks/overview.md#symbolic-codes).

Без сообщения команда пропускает:

-  неустановленные модули и модули, которые не удалось подключить,

-  PHP-файлы своих модулей, при подключении которых возникла ошибка,

-  папки `lib` модулей из `/bitrix/modules/`,

-  классы из `ormuf.php`, если их модуль не подключен. Поэтому запуск `-m tasks` может не найти ни одного класса. Укажите вместе с ним свой модуль с папкой `lib`, например `-m vendor.module,tasks`, тогда команда подключит модуль `tasks` сама.

Когда меняется карта полей в классе таблицы, запустите команду снова, чтобы IDE показывала актуальные методы.

## Настроить сканирование модулей

Опция `-m` или `--modules` задает модули для обработки. По умолчанию она имеет значение `main`, и команда описывает только пользовательские поля этого модуля. Чтобы обработать собственный модуль, передайте его идентификатор. Несколько идентификаторов перечислите через запятую без пробелов, а для обработки всех модулей укажите `all`.

Выберите нужный вариант запуска.

```bash prompt="$"
# Один модуль
$ php bitrix.php orm:annotate -m vendor.module

# Несколько модулей, перечисляйте через запятую без пробелов
$ php bitrix.php orm:annotate -m vendor.module,vendor.other

# Все модули
$ php bitrix.php orm:annotate -m all
```

## Выбрать файл для аннотаций

Необязательный аргумент `output` задает путь к файлу результата. Относительный путь команда отсчитывает от текущей рабочей папки. Папка для файла должна существовать, команда ее не создает. Строка `Map has been saved to` появляется, даже если записать файл не удалось, поэтому проверьте, что файл появился или обновился.

Чтобы сохранить аннотации в `/bitrix/modules/vendor_orm.php` при запуске из `/bitrix/`, передайте путь после имени команды.

```bash prompt="$"
$ php bitrix.php orm:annotate modules/vendor_orm.php -m vendor.module
```

Опция `--inside` сохраняет аннотации внутри модуля, в `/local/modules/<id>/meta/orm.php`. Папку `meta` команда создает сама. Для этого выберите один модуль через `-m`. В таком режиме команда использует путь внутри модуля вместо аргумента `output`. При выборе нескольких модулей или значения `all` опция не действует, и команда записывает результат по пути `output`, а если он не указан — в файл по умолчанию.

{% note warning "" %}

Используйте `--inside` только для модулей из `/local/modules/` и всегда указывайте `-m`. Для модуля ядра, например `iblock`, команда создаст папку `/local/modules/iblock/`. Ядро ищет модули сначала в `/local/modules/`, поэтому перестанет загружать классы `iblock` из `/bitrix/modules/`. Если это произошло, удалите созданную папку.

{% endnote %}

Чтобы сохранить аннотации в `/local/modules/vendor.module/meta/orm.php`, выполните команду с опцией `--inside`.

```bash prompt="$"
$ php bitrix.php orm:annotate -m vendor.module --inside
```

## Управлять аннотациями

Команда обновляет файл результата выборочно. При повторном запуске она перезаписывает аннотации найденных классов, а остальные сохраняет без изменений. Аннотации удаленных и переименованных классов тоже остаются в файле.

Чтобы убрать устаревшие аннотации, добавьте опцию `-c` или `--clean`. Команда не прочитает прежнее содержимое файла и запишет в него только классы модулей из `-m`.

{% note warning "" %}

С опцией `-c` и одним модулем команда удалит из файла аннотации всех остальных модулей. Без `-m` в файле останутся только аннотации модуля `main`. Если файл общий, перечислите в `-m` все нужные модули или укажите `all`.

{% endnote %}

Опция действует только на файл результата текущего запуска. Файлы `meta/orm.php` модулей ядра она не меняет.

**Пример.** Команда заново создает файл по умолчанию с аннотациями всех модулей.

```bash prompt="$"
$ php bitrix.php orm:annotate -c -m all
```

## Получить справку по команде

Посмотреть все параметры команды можно с помощью `help`.

```bash prompt="$"
$ php bitrix.php help orm:annotate
```

## Что дальше

-  [Консольные команды](../framework/console-commands.md)

-  [Объекты](./objects.md)

-  [Коллекции](./collections.md)

-  [Введение и базовые концепции инфоблоков](../modules/iblocks/overview.md)
