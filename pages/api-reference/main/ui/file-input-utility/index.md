---
title: FileInputUtility — контроль файлов формы
description: Класс Bitrix\Main\UI\FileInputUtility хранит в сессии список файлов поля загрузки и отбрасывает идентификаторы файлов, которых в этом списке нет.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UI`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `FileInputUtility` нужен в коде, который сохраняет форму с полем загрузки файлов. Поле загружает файл отдельным запросом, а форма отправляет только идентификатор файла в скрытом поле. Пользователь может подставить в запрос любое число, в том числе идентификатор чужого файла.

Чтобы отбросить такую подмену, класс запоминает в сессии файлы, которые сервер привязал к полю. При сохранении формы метод [checkFiles](check-files.md) оставляет только эти файлы.

Компонент `bitrix:main.file.input` выводит поле, которое работает с классом. Он сам регистрирует поле и файлы, а коду формы остается проверить файлы при сохранении. Вызов компонента описан в статье [Загрузка файлов Uploader](../../../../ui/uploader.md#show-upload-field). Если поле выводит ваш код, вызывайте методы регистрации сами.

Класс [FileInput](../../../../ui/file-input.md) для административного раздела не использует `FileInputUtility`.

## Как устроен контроль {#control}

У поля загрузки два идентификатора:

- `controlId` — имя поля в коде, например `unit_documents`. Разработчик задает его сам и указывает одно и то же имя при выводе и при обработке формы.
- `CID` — идентификатор одного вывода поля. Метод [registerControl](register-control.md) создает новый `CID` при каждом вызове, если не передать готовый. Если пользователь открыл форму в двух вкладках, у поля один `controlId` и два `CID`.

Класс хранит данные в сессии пользователя. Константы класса задают имена ключей и срок регистрации.

| Константа | Значение | Описание |
| --- | --- | --- |
| `SESSION_LIST` | `MFI_SESSIONS` | Ключ сессии со списком полей. Для каждого `controlId` в нем лежат `CID`, время регистрации и значение `bitrix_sessid()` |
| `SESSION_VAR_PREFIX` | `MFI_UPLOADED_FILES_` | Начало ключа сессии со списком файлов. Полный ключ — префикс и `CID` |
| `SESSION_TTL` | `86400` | Срок регистрации `CID` в секундах — сутки |

## Порядок вызовов

**При выводе формы:**

1. Зарегистрируйте поле методом [registerControl](register-control.md) и получите `CID`.
2. Проверьте права пользователя на объект. Затем методом [registerFile](register-file.md) привяжите к `CID` файлы, которые уже сохранены в объекте и которые пользователь вправе скачать и удалить.

**При загрузке файла отдельным запросом:**

1. Проверьте `CID` из запроса методом [isCidRegistered](is-cid-registered.md) или [getControlByCid](get-control-by-cid.md).
2. Проверьте идентификатор сессии функцией `check_bitrix_sessid`, а также тип и размер файла.
3. Сохраните файл и привяжите его к `CID` методом [registerFile](register-file.md).

**При обработке формы:**

1. Проверьте идентификатор сессии функцией `check_bitrix_sessid` и право пользователя менять объект. Методы класса этого не делают.
2. Методом [checkDeletedFiles](check-deleted-files.md) удалите файлы, которые пользователь отметил к удалению. Запомните список, который вернул метод.
3. Приведите идентификаторы файлов из запроса к целым числам и передайте их массивом в метод [checkFiles](check-files.md). Исключите из результата удаленные файлы.
4. Сохраните оставшиеся идентификаторы.

Компонент `bitrix:main.file.input` выполняет первые два этапа. При выводе он регистрирует поле с `controlId` из параметра `CONTROL_ID` и привязывает файлы из параметра `INPUT_VALUE`.

Скрипт `ajax.php` компонента принимает запросы на загрузку, скачивание и удаление файла. Он проверяет `CID` и `bitrix_sessid()`, но не права на объект. После загрузки скрипт вызывает `registerFile`.

Ядро само проверяет файлы при сохранении пользовательских полей типа «Файл». Если сессия доступна, класс `Bitrix\Main\UserField\Types\FileType` вызывает `checkDeletedFiles` и `checkFiles`. Имя `controlId` для них возвращает метод [getUserFieldCid](get-user-field-cid.md).

Класс `FileType` не проверяет идентификатор сессии в запросе и права на объект. Проверяйте их в коде, который сохраняет поле.

## От чего защищает класс

Класс проверяет только одно условие — привязал ли сервер этот файл к этому полю в текущей сессии. Если код сохраняет только результат `checkFiles`, форма не примет идентификатор файла, который пользователь подобрал или взял из другой формы с другим `controlId`.

Класс не проверяет:

- права пользователя на файл и на объект, который он меняет,
- идентификатор сессии `bitrix_sessid()` в запросе,
- существование, тип и размер файла,
- объект, для которого пользователь открыл форму.

Если формы двух товаров используют один `controlId`, файл из формы первого товара пройдет проверку в форме второго. Чтобы разделить их, добавьте в `controlId` идентификатор объекта. При обработке формы составляйте `controlId` в коде, не берите его из запроса.

{% note warning "" %}

Привязывайте через `registerFile` и параметр `INPUT_VALUE` только файлы, которые пользователь вправе скачать и удалить. Проверьте это право до привязки. Не передавайте непроверенные идентификаторы из запроса.

Привязка открывает доступ к файлу. По запросу GET или POST скрипт `ajax.php` компонента отдает привязанный файл на скачивание или удаляет его. Скрипт проверяет регистрацию `CID` в текущей сессии, `bitrix_sessid()` и привязку файла, но не права на файл и объект. Файл он удаляет сразу, до сохранения формы.

Если пользователь может только просматривать объект, не выводите для него поле загрузки.

{% endnote %}

Таблица показывает, как ведут себя методы в трех случаях:

- сервер не привязывал файл к полю,
- `CID` зарегистрирован в другой сессии,
- регистрация `CID` устарела — прошло больше суток или изменилось значение `bitrix_sessid()`.

| Метод | Файл не привязан | `CID` из другой сессии | Регистрация устарела |
| --- | --- | --- | --- |
| [checkFiles](check-files.md) | Убирает идентификатор из массива | Не видит файлы другой сессии и убирает их идентификаторы из массива | Оставляет идентификатор в массиве |
| [checkFile](check-file.md) | `false` | `false` | `true` |
| [checkDeletedFiles](check-deleted-files.md) | Не удаляет файл | Не удаляет файл | Удаляет файл |
| [unRegisterFile](un-register-file.md) | `false` | `false` | Снимает привязку, возвращает `true` |
| [getControlByCid](get-control-by-cid.md) | Не проверяет файлы | `null` | `null`, удаляет регистрацию и список файлов |
| [isCidRegistered](is-cid-registered.md) | Не проверяет файлы | `false` | `false`, удаляет регистрацию и список файлов |

Только методы `registerControl`, `getControlByCid` и `isCidRegistered` проверяют, не устарела ли регистрация. Пока ни один из них не удалил устаревшую запись, остальные методы продолжают с ней работать.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [instance](instance.md) | Возвращает общий объект класса | |
| [__construct](construct.md) | Создает отдельный объект класса | |
| [isAccessible](is-accessible.md) | Проверяет, может ли код начать сессию | |
| [registerControl](register-control.md) | Регистрирует поле загрузки в сессии и возвращает `CID` | |
| [registerFile](register-file.md) | Привязывает файл к `CID` | |
| [unRegisterFile](un-register-file.md) | Снимает привязку файла к `CID` | |
| [checkFiles](check-files.md) | Оставляет в массиве только файлы поля | |
| [checkDeletedFiles](check-deleted-files.md) | Удаляет файлы поля, которые пользователь отметил в форме | |
| [checkFile](check-file.md) | Проверяет, привязан ли файл к `CID` | |
| [getControlByCid](get-control-by-cid.md) | Возвращает `controlId` по `CID` | |
| [isCidRegistered](is-cid-registered.md) | Проверяет, зарегистрирован ли `CID` | |
| [getUserFieldCid](get-user-field-cid.md) | Возвращает `controlId` для пользовательского поля | |

## Пример обработки формы

**Пример.** Код сохраняет два файла и привязывает к полю только первый. Потом он проверяет массив, в который пользователь подставил идентификатор второго файла:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\UI\FileInputUtility;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$session = Application::getInstance()->getSession();
$controls = $session[FileInputUtility::SESSION_LIST] ?? null;

$utility = FileInputUtility::instance();
$cid = $utility->registerControl('', 'demo_api_documents');

$file = [
    'name' => 'demo_api_scan.txt',
    'type' => 'text/plain',
    'MODULE_ID' => 'main',
];
$uploadedId = (int)\CFile::SaveFile($file + ['content' => 'Unit passport'], 'main');
$foreignId = (int)\CFile::SaveFile($file + ['content' => 'Unit warranty'], 'main');

try
{
    // Вывод формы или загрузка: сервер привязывает файл к полю
    $utility->registerFile($cid, $uploadedId);

    // Обработка формы: в запросе два идентификатора, значения приходят строками
    // В рабочем коде до этого места проверьте check_bitrix_sessid() и права на объект
    $requestIds = [(string)$uploadedId, (string)$foreignId];
    $allowedIds = $utility->checkFiles('demo_api_documents', array_map('intval', $requestIds));

    var_dump($allowedIds === [$uploadedId]);
}
finally
{
    \CFile::Delete($uploadedId);
    \CFile::Delete($foreignId);
    $session->remove(FileInputUtility::SESSION_VAR_PREFIX . $cid);
    $session->remove(FileInputUtility::SESSION_LIST);
    if ($controls !== null)
    {
        $session->set(FileInputUtility::SESSION_LIST, $controls);
    }
}
```

Код выведет `bool(true)`. В блоке `finally` код удаляет список файлов примера и возвращает прежний список полей сессии.

## Смотрите также

- [Загрузка файлов Uploader](../../../../ui/uploader.md#check-file-before-save)
- [Сессии](../../../../framework/sessions.md)
- [Application::getSession](../../application/get-session.md)
- [UI\Uploader\File](../uploader/file/index.md)
