---
title: Сессия в разделенном режиме
description: 'Разделенный режим сессии в Bitrix Framework: hot-данные ядра в зашифрованной cookie без блокировки, cold-данные в хранилище general, настройка mode separated в .settings.php, ограничения и доступ через Application::getKernelSession() и getSession().'
---

Хранилище блокирует обычную сессию на время хита — обработки одного запроса к сайту. Запросы одного пользователя, которые работают с сессией, выполняются по очереди, поэтому параллельные AJAX-запросы ждут друг друга.

Разделенный режим сессии снимает эту блокировку для служебных данных ядра. Ядро читает данные авторизации из cookie и не ждет освобождения сессии. Хранилище блокирует сессию с остальными данными только в тех хитах, которые к ним обращаются.

По умолчанию режим выключен. Если в секции `session` файла `/bitrix/.settings.php` нет ключа `mode`, ядро работает в режиме `default` с одной общей сессией.

## Как устроен разделенный режим {#how-it-works}

Ядро ведет две сессии с разными хранилищами — для hot-данных и для cold-данных.

### Hot-данные {#hot-data}

Hot-данные — служебные данные ядра, например данные авторизации пользователя. Их возвращает метод [`Application::getKernelSession()`](../api-reference/main/application/get-kernel-session.md).

- Hot-данные хранятся в зашифрованной cookie. Сессия с hot-данными не ставит блокировку, поэтому параллельные запросы читают авторизацию одновременно.

- Для шифрования ядро берет ключ `crypto_key` из секции `crypto` файла `/bitrix/.settings.php`. Если ключа нет, при записи cookie ядро выбрасывает исключение `\Bitrix\Main\SystemException` с текстом `There is no crypto[crypto_key] in .settings.php. Generate it.`

- Если сайт работает на нескольких серверах, задайте на всех один и тот же `crypto_key`. Cookie, зашифрованную другим ключом, сервер не расшифрует, и хит получит пустые hot-данные — без данных авторизации пользователя.

- Объем hot-данных ограничен размером cookie. Большие данные ядро делит на несколько cookie, и браузер отправляет их все с каждым запросом к сайту. Поэтому данные своего модуля храните в cold-данных.

- Срок жизни cookie задает ключ `lifetime`. Если ключ не задан, cookie живет до закрытия браузера.

### Cold-данные {#cold-data}

Cold-данные — все остальные данные сессии, в том числе данные модулей и компонентов. Их возвращает метод [`Application::getSession()`](../api-reference/main/application/get-session.md).

- Хранилище cold-данных задает ключ `handlers[general]` — файлы, Redis, Memcache или база данных.

- Cold-сессия стартует при первом обращении к данным — вызове метода `get()`, `set()`, `has()` или `remove()`. Сессию стартует и работа с ней как с массивом — чтение, запись, `isset()` и `unset()` элемента, в том числе элемента `$_SESSION`. С этого момента хранилище блокирует сессию до конца хита. В хите без обращения к cold-данным хранилище сессию не блокирует.

- До старта сессии `$_SESSION` содержит объект-обертку, а не массив. Проверка `is_array($_SESSION)` в этот момент вернет `false`. Читайте и записывайте данные через `Application::getSession()`, а не через `$_SESSION`.

- Чтобы хит, который только читает cold-данные, не ждал освобождения сессии, задайте в нем до подключения ядра константу `BX_SECURITY_SESSION_READONLY` со значением `true`. Изменения сессии такой хит не сохраняет. Константа действует для хранилищ `redis`, `memcache` и `database`, для файлов — нет. Подробности — в разделе [Неблокирующие сессии](../framework/sessions.md#non-blocking-sessions) статьи «Сессии».

## Как включить разделенный режим {#enable}

Настройки режима находятся в секции `session` файла `/bitrix/.settings.php`, ключ шифрования — в секции `crypto` того же файла.

1. Проверьте, что в секции `crypto` задан ключ `crypto_key`. Без него ядро выбросит исключение при записи cookie с hot-данными. Как добавить ключ, описано в статье [Защищенные cookie](../security/secure-cookies.md).

2. Укажите `'mode' => 'separated'`.

3. Задайте `lifetime` — время жизни cookie с hot-данными в секундах, например `14400`, то есть четыре часа.

4. Добавьте в `handlers` ключ `'kernel' => 'encrypted_cookies'`.

5. Задайте хранилище cold-данных в ключе `general`. Если ключа нет, ядро хранит cold-данные в файлах.

**Пример.** Секция `session` включает разделенный режим, hot-данные хранятся в cookie четыре часа, cold-данные — в файлах:

```php
// bitrix/.settings.php
return [
    // ...
    'session' => [
        'value' => [
            'mode' => 'separated',
            'lifetime' => 14400,
            'handlers' => [
                'kernel' => 'encrypted_cookies',
                'general' => [
                    'type' => 'file',
                ],
            ],
        ],
    ],
];
```

{% note warning "" %}

Другие конфигурационные файлы, например `.settings_extra.php`, могут переопределить эти настройки. Если режим не включился, проверьте секцию `session` в этих файлах.

{% endnote %}

Ключ и режим можно задать консольными командами `main:settings:crypto-set` и `main:settings:session-set`. Если команд нет в выводе `php bitrix.php list`, настройте секции вручную по шагам выше. Если `bitrix.php` выводит `Symfony Console is not installed`, установите зависимости ядра по статье [Composer](../get-started/composer.md).

- `main:settings:crypto-set` без опции `--key` записывает в секцию `crypto` случайный ключ из 32 символов. Для нескольких серверов передайте общий ключ в опции `--key`. Если ключ уже задан, не запускайте команду — она заменит его новым.

- `main:settings:session-set` требует опции `--mode` и `--general`. С опцией `--mode=separated` команда требует также ключ `crypto_key` и опцию `--kernel=encrypted_cookies`. Без ключа команда завершается ошибкой `Separated session mode requires a crypto key. Run: php bitrix.php main:settings:crypto-set`, без опции `--kernel` — ошибкой `Session kernel handler is required for separated mode`.

**Пример.** Команды задают ключ шифрования и включают разделенный режим, cold-данные хранятся в файлах:

```bash prompt="$"
$ cd /path/to/document_root/bitrix
$ php bitrix.php main:settings:crypto-set --format=json
$ php bitrix.php main:settings:session-set --mode=separated --kernel=encrypted_cookies --general=file --format=json
```

Опция `--format=json` выводит результат в JSON. В табличном формате, который выбран по умолчанию, команды записывают секцию, но выводят `Failed to execute command`. Текущую секцию `session` выводит команда `php bitrix.php main:settings:session-get --format=json`.

Обе команды заменяют секцию целиком. Команда `main:settings:session-set` записывает только ключи `mode` и `handlers`, поэтому ключ `lifetime` добавьте в секцию вручную.

Опции для хранилищ `redis` и `memcache` выводит команда `php bitrix.php help main:settings:session-set`. Команды записывают секцию с флагом `readonly`, который защищает ее от изменений через API. Подробности — в разделе [Как просмотреть список команд](../framework/console-commands.md#list-commands) статьи «Консольные команды».

### Ключи секции session {#settings-keys}

Таблица описывает настройки разделенного режима в секции `session`.

| Ключ | Описание |
|---|---|
| mode<br>`string` | Режим сессии. `separated` — разделенный режим, `default` — одна общая сессия. По умолчанию `default` |
| lifetime<br>`int` | Время жизни cookie с hot-данными в секундах. Действует только в режиме `separated`. По умолчанию `0` — cookie живет до закрытия браузера |
| handlers[kernel]<br>`string` | Хранилище hot-данных. Обязателен в режиме `separated`. Допустимо только значение `encrypted_cookies` |
| handlers[general]<br>`array`, `string` | Хранилище cold-данных. Тип хранилища задает ключ `type`. Строка задает только тип хранилища, например `'file'`. Если `general` не задан, данные хранятся в файлах |

Ключ `type` в `handlers[general]` задает хранилище cold-данных.

| Значение | Хранилище cold-данных |
|---|---|
| `file` | Файлы в папке из ключа `savePath` в `handlers[general]`. Если ключ не задан — в папке из настройки `session.save_path` PHP |
| `redis` | Сервер Redis. Нужно расширение PHP `redis` |
| `memcache` | Сервер Memcache. Нужно расширение PHP `memcache` |
| `database` | Таблица базы данных сайта |

Параметры подключения к Redis, Memcache и базе данных и примеры конфигураций описаны в разделе [Конфигурация хранения данных](../framework/sessions.md#storage-config) статьи «Сессии».

### Ошибки конфигурации {#config-errors}

Ядро проверяет секцию `session` при инициализации сессии и выбрасывает исключение `\Bitrix\Main\NotSupportedException`, если:

- в режиме `separated` нет ключа `handlers[kernel]` — текст `There is no handler for kernel session`,
- в режиме `separated` ключ `handlers[kernel]` содержит значение, отличное от `encrypted_cookies`, — текст `Invalid settings. Kernel session works only with "encrypted_cookies"`,
- `type` в `handlers[general]` содержит неизвестное значение — текст `Unknown session handler {<значение type>}`, например `Unknown session handler {redis2}`.

Значение `mode` ядро сравнивает с `default` и `separated` с учетом регистра. Если в значении опечатка, например `separate` или `Separated`, ядро не создает сессию, и хит завершается ошибкой `TypeError`.

Чтобы временно выключить разделенный режим без правки `.settings.php`, задайте константу `BX_FORCE_DISABLE_SEPARATED_SESSION_MODE` со значением `true` до подключения ядра. Ядро работает в режиме `default` с тем же хранилищем `general`. Константа снимает только ошибки ключа `handlers[kernel]`. Ошибку `Unknown session handler` константа не снимает — исправьте значение `type` в `handlers[general]`.

## Как работать с hot- и cold-данными из кода {#code}

Данные своего модуля читайте и записывайте через объект из `Application::getSession()`. Объект реализует интерфейсы `\Bitrix\Main\Session\SessionInterface` и `\ArrayAccess`, поэтому данные читают и записывают методами `get()`, `set()`, `has()`, `remove()` или как элементы массива. Методы описаны в статье [Сессии](../framework/sessions.md).

Метод `Application::getKernelSession()` возвращает сессию с hot-данными ядра. Класс объекта зависит от режима.

| Режим | Класс объекта | Где хранятся данные |
|---|---|---|
| `separated` | `\Bitrix\Main\Session\KernelSession` | В зашифрованных cookie, отдельно от `getSession()` |
| `default` | `\Bitrix\Main\Session\KernelSessionProxy` | В общей сессии вместе с данными из `getSession()` |

**Пример.** Код определяет режим сессии по классу объекта hot-данных, записывает формат отчета в cold-данные и читает его обратно:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Session\KernelSessionProxy;

$application = Application::getInstance();

$isSeparated = !($application->getKernelSession() instanceof KernelSessionProxy);

// В режиме separated первое обращение стартует cold-сессию и блокирует ее до конца хита
$session = $application->getSession();
$session->set('report_format', 'pdf');

echo $isSeparated ? 'separated' : 'default', PHP_EOL;
echo $session->get('report_format'), PHP_EOL;
```

В режиме `separated` код выведет `separated` и `pdf`, в режиме `default` — `default` и `pdf`.

Если AJAX-обработчику нужны только данные авторизации, получайте их через объект текущего пользователя `$USER` или `\Bitrix\Main\Engine\CurrentUser::get()` и не обращайтесь в обработчике к `getSession()` и `$_SESSION`. Объект `$USER` читает данные авторизации из hot-данных, поэтому такой обработчик не стартует cold-сессию и не ждет ее освобождения. Способы проверить авторизацию описаны в разделе [Проверить авторизацию](../cms-basics/users.md#check-auth) статьи «Пользователи».

## Что дальше {#next}

- [Сессии](../framework/sessions.md) — работа с объектом сессии, сессионный кеш, неблокирующие и виртуальные сессии, хранилища.
- [Защищенные cookie](../security/secure-cookies.md) — ключ `crypto_key` и деление зашифрованных данных на несколько cookie.
- [Application::getKernelSession](../api-reference/main/application/get-kernel-session.md) — сессия с hot-данными ядра.
- [Application::getSession](../api-reference/main/application/get-session.md) — сессия с cold-данными.
- [Конфигурация ядра](../framework/settings.md) — структура файла `.settings.php`.
