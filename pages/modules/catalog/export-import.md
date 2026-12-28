---
title: Экспорт и импорт
description: 'Экспорт и импорт. Модуль Торговый каталог Bitrix: профили обмена, PHP-шаблоны и сценарии выгрузки и загрузки товаров.'
---

Импорт и экспорт в модуле каталога работают через профили и PHP-шаблоны. Профиль хранит имя рабочего шаблона в поле `FILE_NAME`, а параметры запуска — в поле `SETUP_VARS`. Шаблон выгружает товары в файл, читает файл импорта, обновляет карточки товаров, цены или остатки.

Для обмена данными подготовьте рабочий шаблон, передайте ему настройки через профиль, запустите экспорт или импорт и проверьте результат.

## Как устроен обмен

Шаблоны размещают в папках проекта:

-  экспорт — в `/bitrix/php_interface/include/catalog_export/`,

-  импорт — в `/bitrix/php_interface/include/catalog_import/`.

Имя рабочего скрипта шаблона заканчивается на `_run.php`. При запуске по профилю система подключает файл с этим суффиксом.

Файл `_setup.php` рядом с рабочим скриптом используют для мастера настроек в административной части.

Профиль связывает настройки и рабочий файл. В `FILE_NAME` хранится имя шаблона без `_run.php`, а в `SETUP_VARS` — строка параметров. Если профиль не помечен как `DEFAULT_PROFILE`, при запуске система передает эти параметры в шаблон как обычные PHP-переменные, например `$IBLOCK_ID`, `$SETUP_FILE_NAME` или `$URL_DATA_FILE`. Переменные создает функция `extract()` с флагом `EXTR_SKIP` до подключения шаблона. Поэтому присваивание в шаблоне заменит значение из профиля. Если имя параметра совпадет со служебной переменной запуска, например `profile_id` или `strFile`, параметр в шаблон не попадет. При запуске из административной части заняты также имена параметров запроса: `STEP`, `ACTION`, `ACT_FILE`, `PROFILE_ID`, `lang`. Не используйте их для параметров шаблона.

{% note warning "" %}

Перед выполнением примеров кода подключите модули `iblock` и `catalog`, проверьте права пользователя на чтение и изменение каталога. Товарный инфоблок подготовьте по статье [Работа с товарами и торговыми предложениями](./products-and-offers.md).

{% endnote %}

Права на обмен отличаются от прав на чтение и изменение каталога. Методы `CCatalogExport` и `CCatalogImport` права не проверяют, проверку выполняет вызывающий код. Настройку профиля экспорта защищает действие `ActionDictionary::ACTION_CATALOG_EXPORT_EDIT`, запуск — `ACTION_CATALOG_EXPORT_EXECUTION`. Для импорта используйте действия `ACTION_CATALOG_IMPORT_EDIT` и `ACTION_CATALOG_IMPORT_EXECUTION`. Права проверяет метод `AccessController::getCurrent()->check()`, пример проверки есть в статье [Складской учет](./inventory-management.md). Классы `AccessController` и `ActionDictionary` находятся в пространстве имен `\Bitrix\Catalog\Access`. Для экспорта и импорта передайте в `check()` только действие, второй аргумент не нужен. Установка агента и задания cron на административной странице требует права `edit_php`.

## Выбрать сценарий

Сценарий зависит от того, что нужно сделать с данными каталога.

#|
|| Сценарий | Что подготовить ||
|| Разовая выгрузка товаров в файл | Шаблон экспорта и профиль с путем к файлу результата ||
|| Регулярная выгрузка по расписанию | Профиль экспорта с `IN_AGENT` или `IN_CRON` и настройка запуска агента или cron ||
|| Разовая загрузка файла | Шаблон импорта и профиль с путем к файлу данных ||
|| Мастер с настройками в административной части | Файл `_setup.php`, который собирает параметры и передает их рабочему шаблону ||
|| Обновление существующих профилей | Методы `GetList()`, `GetByID()`, `Update()` и `Delete()` классов `CCatalogExport` и `CCatalogImport` ||
|#

Если нужно загрузить цены, остатки или торговые предложения, используйте шаблон импорта как точку входа. Внутри шаблона вызывайте API из статей [Работа с товарами и торговыми предложениями](./products-and-offers.md), [Доступность, цены и подписка](./availability-prices-subscription.md) и [Складской учет](./inventory-management.md).

## Экспорт

Экспорт выгружает данные каталога в файл. Для запуска подготовьте рабочий шаблон, сохраните настройки в профиле и вызовите профиль вручную, агентом или через cron.

### Подготовить шаблон экспорта {#prepare-export-template}

Пользовательский шаблон экспорта размещают в `/bitrix/php_interface/include/catalog_export/`. В шаблоне должен быть весь код, который нужен для выгрузки данных. Предустановленные шаблоны могут только подключать рабочие скрипты.

Шаблон экспорта — обычный PHP-скрипт без вывода данных на экран. Версия PHP — 8.2 и выше. Метод `CCatalogExport::PreGenerateExport()` подключает шаблон внутри статического метода, поэтому глобальные переменные ядра шаблон объявляет сам. Если шаблону нужны `$USER` или `$APPLICATION`, добавьте в начало `global $USER;` или `global $APPLICATION;`. Штатный шаблон `csv_new_run.php` так и делает и создает временного пользователя, когда авторизованного нет. В агенте авторизованного пользователя нет, агент выполняет код с `$USER = null`. В cron скрипт запускается с флагом `BX_CAT_CRON`.

Если файла с именем профиля нет в папке проекта, метод ищет шаблон в `/bitrix/modules/catalog/load/`. Дайте шаблону собственное имя. Имена штатных шаблонов, например `csv_new`, уже заняты: установщик создает в папке проекта файлы, которые подключают скрипты модуля.

В примере ниже `$IBLOCK_ID` — идентификатор инфоблока каталога. Профиль передает его в шаблон через `SETUP_VARS`, а шаблон приводит значение к числу и сохраняет в `$productIblockId`.

Ключевые переменные шаблона экспорта:

-  `$SETUP_FILE_NAME` — путь к файлу данных, в который шаблон записывает результат. Путь может быть относительным или абсолютным. После ручного запуска административная страница покажет ссылку на файл с путем от корня сайта.

-  `$strExportErrorMessage` — текст ошибки экспорта. Административная страница показывает его при ручном запуске и считает экспорт неудачным.

Файл шаблона `furniture_csv_run.php`:

```php
<?php
//<title>Экспорт мебели в CSV</title>

$productIblockId = (int)$IBLOCK_ID;
$exportFile = (string)$SETUP_FILE_NAME;
$allowedDirectory = '/upload/export/';
$strExportErrorMessage = '';

if ($productIblockId <= 0)
{
    $strExportErrorMessage = 'Не выбран инфоблок каталога';
}
elseif ($exportFile === '')
{
    $strExportErrorMessage = 'Не указан файл экспорта';
}
else
{
    $exportFile = \Rel2Abs('/', $exportFile);

    if (preg_match(BX_CATALOG_FILENAME_REG, $exportFile))
    {
        $strExportErrorMessage = 'В пути к файлу экспорта есть недопустимые символы';
    }
    elseif (mb_strtolower(mb_substr($exportFile, mb_strlen($exportFile) - 4)) !== '.csv')
    {
        $strExportErrorMessage = 'Файл экспорта должен иметь расширение .csv';
    }
    elseif (strncmp($exportFile, $allowedDirectory, strlen($allowedDirectory)) !== 0)
    {
        $strExportErrorMessage = 'Файл экспорта должен находиться в /upload/export/';
    }
    else
    {
        $filePath = $_SERVER['DOCUMENT_ROOT'] . $exportFile;
        \CheckDirPath($filePath);
        $file = fopen($filePath, 'wb');

        if (!$file)
        {
            $strExportErrorMessage = 'Не удалось открыть файл экспорта';
        }
        else
        {
            // пустой escape сохраняет обратный слеш в конце значения
            fputcsv($file, ['ID', 'XML_ID', 'NAME'], ';', escape: '');

            $elementsIterator = \CIBlockElement::GetList(
                ['ID' => 'ASC'],
                [
                    'IBLOCK_ID' => $productIblockId,
                    'ACTIVE' => 'Y',
                ],
                false,
                false,
                ['ID', 'XML_ID', 'NAME']
            );

            while ($element = $elementsIterator->Fetch())
            {
                fputcsv(
                    $file,
                    [
                        (int)$element['ID'],
                        (string)$element['XML_ID'],
                        (string)$element['NAME'],
                    ],
                    ';',
                    escape: ''
                );
            }

            fclose($file);
        }
    }
}

if ($strExportErrorMessage !== '')
{
    \CheckDirPath($_SERVER['DOCUMENT_ROOT'] . '/upload/export/'); // каталога может еще не быть
    \Bitrix\Main\Diag\Debug::writeToFile(
        $strExportErrorMessage,
        date('Y-m-d H:i:s'),
        '/upload/export/furniture-errors.log'
    );
}
```

Вторая строка шаблона — комментарий `//<title>`. Административная страница ищет `<title>` в первых 1500 байтах файла `_run.php` и показывает найденный текст как название шаблона, а без него — имя файла.

Этот пример выгружает только карточки элементов инфоблока. В вызове `CIBlockElement::GetList()` первый массив задает сортировку по `ID`, второй — фильтр по инфоблоку и активности, последний — поля, которые попадут в CSV. Если нужно добавить цены, остатки или свойства, расширьте выборку и получите дополнительные данные через API каталога.

Строка, которую вернул `PreGenerateExport()`, не означает, что шаблон закончил работу без ошибок. Метод не читает `$strExportErrorMessage`. Он обновляет дату последнего запуска и возвращает строку для агента, а переменную показывает только административная страница. Если профиль запускают методом, агентом или cron, ошибку в журнал записывает сам шаблон, как в примере.

### Подготовить мастер экспорта

Мастер экспорта задает дополнительные параметры шаблона, например инфоблок, группы товаров и путь к файлу данных. Если шаблону не нужны дополнительные параметры, файл `_setup.php` можно не создавать.

Мастер может состоять из нескольких шагов. Номер текущего шага хранит переменная `$STEP`, страница получает его из запроса. При переходе к следующему шагу увеличьте `$STEP`. На последнем шаге установите `$FINITE = true`. После этого система передаст управление шаблону экспорта или сохранит профиль.

Вывод мастера на последнем шаге страница буферизует и отбрасывает, поэтому сообщения после установки `$FINITE = true` в интерфейсе не появятся.

Каждый шаг мастера — отдельный запрос, переменные между шагами не сохраняются. Список полей `$SETUP_FIELDS_LIST` система читает только после последнего шага. Задавайте его в ветке, где установлен `$FINITE = true`, или передавайте скрытым полем формы вместе с остальными параметрами.

Действие мастера приходит в переменной `$ACTION`:

-  `EXPORT_SETUP` — создать профиль экспорта,

-  `EXPORT_EDIT` — изменить профиль экспорта,

-  `EXPORT_COPY` — скопировать профиль экспорта,

-  `EXPORT` — запустить экспорт по профилю.

После окончания мастера подготовьте переменные:

-  `$SETUP_FIELDS_LIST` — список имен переменных, которые установил мастер. Имена разделяют запятыми.

-  `$SETUP_PROFILE_NAME` — название профиля. Переменная нужна, если действие мастера создает, изменяет или копирует профиль экспорта, то есть при `EXPORT_SETUP`, `EXPORT_EDIT` и `EXPORT_COPY`.

Для пути к файлу данных используйте `$SETUP_FILE_NAME`, чтобы после ручного запуска административная страница показала ссылку на созданный файл.

Поля из `$SETUP_FIELDS_LIST` попадут в `SETUP_VARS` профиля. При запуске профиля система разберет эту строку и создаст одноименные переменные в рабочем шаблоне.

Мастер экспорта в примере — один файл `furniture_csv_setup.php` из двух частей: обработка запроса и [форма](#setup-form).

Первая часть проверяет параметры и передает список полей в профиль. При редактировании и копировании профиля она подставляет в форму сохраненные значения из массива `$arOldSetupVars`, который готовит административная страница.

```php
<?php

$errorMessage = '';
$STEP = (int)$STEP;

if ($STEP === 1 && in_array($ACTION, ['EXPORT_EDIT', 'EXPORT_COPY'], true))
{
    $IBLOCK_ID = $arOldSetupVars['IBLOCK_ID'] ?? 0;
    $SETUP_FILE_NAME = $arOldSetupVars['SETUP_FILE_NAME'] ?? '';
    $SETUP_PROFILE_NAME = $arOldSetupVars['SETUP_PROFILE_NAME'] ?? '';
}

if ($STEP > 1)
{
    $IBLOCK_ID = (int)($IBLOCK_ID ?? 0);

    if ($IBLOCK_ID <= 0)
    {
        $errorMessage .= 'Инфоблок не выбран.<br>';
    }

    if ((string)($SETUP_FILE_NAME ?? '') === '')
    {
        $errorMessage .= 'Не указан файл данных.<br>';
    }

    if (
        in_array($ACTION, ['EXPORT_SETUP', 'EXPORT_EDIT', 'EXPORT_COPY'], true)
        && (string)($SETUP_PROFILE_NAME ?? '') === ''
    )
    {
        $errorMessage .= 'Не указано имя профиля.<br>';
    }

    if ($errorMessage !== '')
    {
        $STEP = 1;
    }
}

if ($STEP === 2)
{
    $SETUP_FIELDS_LIST = 'IBLOCK_ID,SETUP_FILE_NAME';
    $FINITE = true;
}
?>
```

#### Форма мастера {#setup-form}

Вторая часть `furniture_csv_setup.php` выводит форму. Тег `<form>` мастер добавляет сам, административная страница его не создает.

Страница обрабатывает запрос только с действующей сессией, поэтому форма отправляет поле сессии, которое выводит `bitrix_sessid_post()`. В скрытых полях передайте номер следующего шага `STEP`, имя шаблона без `_run.php` в `ACT_FILE` и текущее действие `ACTION`. При редактировании и копировании профиля нужен еще `PROFILE_ID`, без него страница вернет ошибку.

Значения полей экранируйте через `htmlspecialcharsbx()`, ошибку выводите сообщением административного интерфейса.

```php
<?php
if ($errorMessage !== '')
{
    \CAdminMessage::ShowMessage([
        'MESSAGE' => $errorMessage,
        'TYPE' => 'ERROR',
        'HTML' => true, // в тексте ошибки есть теги <br>
    ]);
}
?>
<form method="post" action="<?= htmlspecialcharsbx($APPLICATION->GetCurPage()) ?>">
    <?= bitrix_sessid_post() ?>
    <input type="hidden" name="lang" value="<?= LANGUAGE_ID ?>">
    <input type="hidden" name="STEP" value="2">
    <input type="hidden" name="ACT_FILE" value="<?= htmlspecialcharsbx((string)$_REQUEST['ACT_FILE']) ?>">
    <input type="hidden" name="ACTION" value="<?= htmlspecialcharsbx((string)$ACTION) ?>">
    <input type="hidden" name="PROFILE_ID" value="<?= (int)($PROFILE_ID ?? 0) ?>">
    <label>Инфоблок <input type="text" name="IBLOCK_ID" value="<?= (int)($IBLOCK_ID ?? 0) ?>"></label>
    <label>Файл экспорта <input type="text" name="SETUP_FILE_NAME" value="<?= htmlspecialcharsbx((string)($SETUP_FILE_NAME ?? '')) ?>"></label>
    <label>Название профиля <input type="text" name="SETUP_PROFILE_NAME" value="<?= htmlspecialcharsbx((string)($SETUP_PROFILE_NAME ?? '')) ?>"></label>
    <input type="submit" name="submit_btn" value="Сохранить">
</form>
```

### Создать профиль экспорта {#create-export-profile}

Чтобы создать профиль экспорта, вызовите метод `CCatalogExport::Add`. В примере `$productIblockId` — идентификатор инфоблока каталога, товары которого нужно выгрузить. Его значение сохраняется в `SETUP_VARS` как параметр `IBLOCK_ID`, чтобы при запуске шаблон получил переменную `$IBLOCK_ID`.

В метод передайте массив с параметрами:

-  `FILE_NAME` — имя шаблона без суффикса `_run.php`, обязательное поле,

-  `NAME` — название профиля, обязательное поле,

-  `SETUP_VARS` — строка с параметрами шаблона в формате URL-запроса,

-  `IN_MENU` — показывать в административном меню, значения `Y` или `N`, по умолчанию `N`,

-  `IN_AGENT` — признак запуска агентом, значения `Y` или `N`, по умолчанию `N`. Метод только записывает значение в профиль, задание агента создают отдельным вызовом `CAgent::AddAgent()`,

-  `IN_CRON` — признак запуска через cron, значения `Y` или `N`, по умолчанию `N`. Строку расписания в `/bitrix/crontab/crontab.cfg` записывает административная страница,

-  `DEFAULT_PROFILE` — назначить профилем по умолчанию, значения `Y` или `N`, по умолчанию `N`,

-  `NEED_EDIT` — требовать редактирования перед запуском, значения `Y` или `N`, по умолчанию `N`.

`FILE_NAME` должен совпадать с именем файла шаблона без суффикса `_run.php`. Например, для файла `furniture_csv_run.php` передайте `furniture_csv`.

```php
$setupVars = http_build_query([
    'IBLOCK_ID' => $productIblockId,
    'SETUP_FILE_NAME' => '/upload/export/furniture.csv',
]);

$exportProfileId = \CCatalogExport::Add([
    'FILE_NAME'       => 'furniture_csv',
    'NAME'            => 'Экспорт мебели в CSV',
    'IN_MENU'         => 'Y',
    'IN_AGENT'        => 'N',
    'IN_CRON'         => 'N',
    'DEFAULT_PROFILE' => 'N',
    'NEED_EDIT'       => 'N',
    'SETUP_VARS'      => $setupVars,
]);

if (!$exportProfileId)
{
    throw new \RuntimeException('Не удалось создать профиль экспорта');
}
```

Метод возвращает идентификатор профиля или `false`, если не заполнены обязательные `FILE_NAME` и `NAME`. В примере результат сохраняется в `$exportProfileId`. Этот идентификатор нужен для запуска, обновления и удаления профиля.

### Запустить экспорт по расписанию {#schedule-export}

Поля `IN_AGENT` и `IN_CRON` — только признаки в профиле. Задание, которое запускает профиль по расписанию, создают отдельно.

Агент вызывает `CCatalogExport::PreGenerateExport()` с идентификатором профиля. Интервал задают в секундах, метод `CAgent::AddAgent()` регистрирует агента в модуле `catalog`. Профилю нужно поставить `IN_AGENT => 'Y'`.

```php
$agentInterval = 24 * 60 * 60;

$agentId = \CAgent::AddAgent(
    'CCatalogExport::PreGenerateExport(' . $exportProfileId . ');',
    'catalog',
    'N',
    $agentInterval,
    '',
    'Y'
);

if (!$agentId)
{
    throw new \RuntimeException('Не удалось создать агента экспорта');
}

\CCatalogExport::Update($exportProfileId, ['IN_AGENT' => 'Y']);
```

Если такой агент уже есть, `AddAgent()` вернет `false`, поэтому блок выполняют один раз.

Метод `PreGenerateExport()` возвращает строку с кодом следующего запуска, и агент продолжает работу. Когда метод вернет `false`, система удалит агента. Параметры `CAgent::AddAgent()` и устройство фоновых задач описаны в статье [Агенты и фоновые задачи](./../../framework/background-jobs.md).

Для cron административная страница добавляет в `/bitrix/crontab/crontab.cfg` строку с запуском `cron_frame.php` и идентификатором профиля. Скрипт `cron_frame.php` лежит в `/bitrix/php_interface/include/catalog_export/`. Перед первым запуском подготовьте этот файл и расписание.

Строка расписания выглядит так:

```text
0 */24 * * * <путь к PHP> -f <корень сайта>/bitrix/php_interface/include/catalog_export/cron_frame.php <ID профиля>
```

Страница дописывает в конец строки перенаправление вывода в `/bitrix/php_interface/include/catalog_export/logs/<ID профиля>.txt`.

Если вы добавили строку расписания вручную, поставьте профилю `IN_CRON => 'Y'` методом `CCatalogExport::Update()`. Иначе при включении cron на административной странице появится вторая строка для того же профиля.

1. Откройте `cron_frame.php` и замените метки: `#DOCUMENT_ROOT#` — на корневой каталог сайта, `#PHP_PATH#` — на путь к PHP, `#SITE_ID#` — на код сайта. Административная страница подставляет `#DOCUMENT_ROOT#` и `#PHP_PATH#`, только когда создает файл сама. Если файл уже есть, она его не меняет. С незамененным `#SITE_ID#` скрипт завершается сообщением `No defined site - $siteID`.

2. Загрузите расписание в cron командой `crontab` с путем к `/bitrix/crontab/crontab.cfg`. Команда заменит все текущие задания пользователя, поэтому сначала перенесите их в этот файл. Страница выполняет команду сама, если включить автоматическую установку заданий.

### Запустить экспорт по профилю {#run-export-profile}

Запуск выполняет `CCatalogExport::PreGenerateExport()`. В метод передайте идентификатор профиля. `CCatalogExport::Add()` возвращает этот идентификатор, а `CCatalogExport::GetByID()` — массив полей профиля, где идентификатор лежит в поле `ID`. Метод приводит аргумент к целому числу, поэтому массив из `GetByID()` передавать нельзя. От непустого массива приведение дает `1`, и запустится профиль с идентификатором `1`.

Метод находит профиль, подключает файл шаблона и обновляет дату последнего запуска. Для профиля, у которого `DEFAULT_PROFILE` не равен `Y`, метод разбирает параметры из `SETUP_VARS` и передает их в шаблон.

```php
$agentCall = \CCatalogExport::PreGenerateExport($exportProfileId);

if ($agentCall === false)
{
    throw new \RuntimeException('Не удалось запустить экспорт по профилю');
}
```

Метод возвращает строку для запуска агента или `false`. Запуск отменяется, если профиль не найден, требует редактирования или файл шаблона отсутствует.

После запуска проверьте файл, путь к которому передан в `SETUP_FILE_NAME`, и журнал ошибок, который ведет шаблон.

### Получить список профилей экспорта {#get-export-profiles}

Метод `CCatalogExport::GetList` возвращает список профилей экспорта.

```php
$profilesIterator = \CCatalogExport::GetList(
    ['NAME' => 'ASC'],
    ['IN_MENU' => 'Y']
);

while ($profile = $profilesIterator->Fetch())
{
    echo $profile['ID'] . ': ' . $profile['NAME'] . "\n";
}

$profileCount = \CCatalogExport::GetList([], [], true);
```

В первом параметре `GetList()` передайте сортировку, во втором — фильтр. В примере метод выбирает профили, которые показываются в административном меню, и сортирует их по названию. Если вызвать метод `GetList()` с третьим параметром `true`, он вернет только количество записей.

Фильтр поддерживает ключи `ID`, `FILE_NAME`, `NAME`, `DEFAULT_PROFILE`, `IN_MENU`, `IN_AGENT`, `IN_CRON`, `NEED_EDIT`, `CREATED_BY` и `MODIFIED_BY`. Значение каждого ключа — строка или число. Префикс `!` означает «не равно». Другие префиксы, неизвестные ключи и пустые значения метод пропускает без ошибки. Например, с фильтром `['=IN_AGENT' => 'Y']` он вернет все профили.

Сортировка поддерживает ключи `NAME`, `FILE_NAME`, `DEFAULT_PROFILE`, `IN_MENU`, `LAST_USE`, `IN_AGENT`, `IN_CRON` и `NEED_EDIT`. Неизвестный ключ сортировки метод заменяет на `ID`.

### Получить профиль экспорта по идентификатору {#get-export-profile}

Один профиль экспорта можно получить через `GetByID()`. В метод передайте идентификатор профиля.

```php
$profile = \CCatalogExport::GetByID($exportProfileId);
```

Метод `GetByID()` возвращает массив полей профиля или `false`, если профиль не найден.

### Обновить профиль экспорта {#update-delete-export-profile}

Чтобы изменить профиль экспорта, используйте `CCatalogExport::Update()`. В метод передайте идентификатор профиля и массив новых значений.

```php
$updatedExportProfileId = \CCatalogExport::Update($exportProfileId, [
    'NAME'       => 'Экспорт мебели в CSV для витрины',
    'SETUP_VARS' => http_build_query([
        'IBLOCK_ID' => $productIblockId,
        'SETUP_FILE_NAME' => '/upload/export/furniture-public.csv',
    ]),
]);

if (!$updatedExportProfileId)
{
    throw new \RuntimeException('Не удалось обновить профиль экспорта');
}
```

Метод `Update()` возвращает переданный идентификатор, даже если записи с таким идентификатором нет. Значение `false` метод возвращает, только когда идентификатор не положительный или не прошла проверка полей. Поэтому после обновления проверьте профиль через `GetByID()`.

### Удалить профиль экспорта {#delete-export-profile}

Чтобы удалить профиль, вызовите `CCatalogExport::Delete()` с его идентификатором.

```php
\CCatalogExport::Delete($exportProfileId);
```

Метод `Delete()` возвращает результат запроса на удаление, даже если строк с таким идентификатором не нашлось. Задание cron метод не удаляет. Агент снимется сам при следующем запуске, когда `PreGenerateExport()` вернет `false`.

## Импорт

Импорт загружает данные из файла в каталог. Для запуска подготовьте рабочий шаблон, передайте путь к файлу через профиль и обработайте строки файла в шаблоне.

### Подготовить шаблон импорта {#prepare-import-template}

Пользовательский шаблон импорта размещают в `/bitrix/php_interface/include/catalog_import/`. В качестве шаблонов система предлагает файлы, которые заканчиваются на `_run.php`. Если рядом есть файл с таким же именем и суффиксом `_setup.php`, система считает его мастером импорта.

Шаблон импорта — обычный PHP-скрипт без вывода данных на экран. Версия PHP — 8.2 и выше. Метод `CCatalogImport::PreGenerateImport()` подключает шаблон внутри статического метода, поэтому глобальные переменные ядра шаблон объявляет сам. Если шаблону нужны `$USER` или `$APPLICATION`, добавьте в начало `global $USER;` или `global $APPLICATION;`. В агенте авторизованного пользователя нет, агент выполняет код с `$USER = null`, а в cron скрипт запускается с флагом `BX_CAT_CRON`.

Если файла с именем профиля нет в папке проекта, метод ищет шаблон в `/bitrix/modules/catalog/load_import/`. Дайте шаблону собственное имя, которое не совпадает с именами штатных шаблонов.

В примере ниже `$IBLOCK_ID` — идентификатор инфоблока каталога, а `$URL_DATA_FILE` — путь к CSV-файлу импорта. Профиль передает эти значения через `SETUP_VARS`, затем шаблон сохраняет их в `$productIblockId` и `$dataFile`.

Ключевые переменные шаблона импорта:

-  `$URL_DATA_FILE` — путь к файлу данных для импорта.

-  `$strImportErrorMessage` — текст ошибки импорта. Административная страница показывает его при ручном запуске и считает импорт неудачным.

Файл шаблона `furniture_csv_run.php`:

```php
<?php
//<title>Импорт мебели из CSV</title>

$productIblockId = (int)$IBLOCK_ID;
$dataFile = (string)$URL_DATA_FILE;
$allowedDirectory = '/upload/import/';
$strImportErrorMessage = '';

if ($productIblockId <= 0)
{
    $strImportErrorMessage = 'Не выбран инфоблок каталога';
}
elseif ($dataFile === '')
{
    $strImportErrorMessage = 'Не указан файл импорта';
}
else
{
    $dataFile = \Rel2Abs('/', $dataFile);

    if (preg_match(BX_CATALOG_FILENAME_REG, $dataFile))
    {
        $strImportErrorMessage = 'В пути к файлу импорта есть недопустимые символы';
    }
    elseif (mb_strtolower(mb_substr($dataFile, mb_strlen($dataFile) - 4)) !== '.csv')
    {
        $strImportErrorMessage = 'Файл импорта должен иметь расширение .csv';
    }
    elseif (strncmp($dataFile, $allowedDirectory, strlen($allowedDirectory)) !== 0)
    {
        $strImportErrorMessage = 'Файл импорта должен находиться в /upload/import/';
    }
    elseif (!is_readable($_SERVER['DOCUMENT_ROOT'] . $dataFile))
    {
        $strImportErrorMessage = 'Файл импорта недоступен для чтения';
    }
    else
    {
        $file = fopen($_SERVER['DOCUMENT_ROOT'] . $dataFile, 'rb');
        $element = new \CIBlockElement;

        if (!$file)
        {
            $strImportErrorMessage = 'Не удалось открыть файл импорта';
        }
        else
        {
            fgetcsv($file, 0, ';', escape: ''); // пропускаем строку заголовков

            while (($row = fgetcsv($file, 0, ';', escape: '')) !== false)
            {
                if ($row === [null] || $row === [''])
                {
                    continue; // пропускаем пустую строку
                }

                [, $xmlId, $name] = array_pad($row, 3, '');

                $xmlId = trim((string)$xmlId);
                $name = trim((string)$name);

                if ($xmlId === '' || $name === '')
                {
                    $strImportErrorMessage = 'В файле импорта есть строка без XML_ID или названия';
                    break;
                }

                $elementRow = \CIBlockElement::GetList(
                    [],
                    [
                        'IBLOCK_ID' => $productIblockId,
                        '=XML_ID' => $xmlId,
                    ],
                    false,
                    false,
                    ['ID']
                )->Fetch();

                if ($elementRow)
                {
                    $result = $element->Update((int)$elementRow['ID'], [
                        'NAME' => $name,
                    ]);
                }
                else
                {
                    $result = $element->Add([
                        'IBLOCK_ID' => $productIblockId,
                        'XML_ID' => $xmlId,
                        'NAME' => $name,
                        'ACTIVE' => 'Y',
                    ]);
                }

                if (!$result)
                {
                    $strImportErrorMessage = $element->LAST_ERROR ?: 'Не удалось сохранить элемент каталога';
                    break;
                }
            }

            fclose($file);
        }
    }
}

if ($strImportErrorMessage !== '')
{
    \CheckDirPath($_SERVER['DOCUMENT_ROOT'] . '/upload/import/'); // каталога может еще не быть
    \Bitrix\Main\Diag\Debug::writeToFile(
        $strImportErrorMessage,
        date('Y-m-d H:i:s'),
        '/upload/import/furniture-errors.log'
    );
}
```

Вторая строка шаблона — комментарий `//<title>`. Административная страница ищет `<title>` в первых 1500 байтах файла `_run.php` и показывает найденный текст как название шаблона, а без него — имя файла.

Пример импортирует только карточки элементов инфоблока. Колонки файла совпадают с файлом из примера экспорта, поэтому выгруженный файл можно загрузить обратно. Перед импортом перенесите его из `/upload/export/` в `/upload/import/`. Первое значение строки — `ID`, его пример пропускает, второе попадает в `$xmlId`, третье — в `$name`. Поле `XML_ID` работает как внешний идентификатор товара. По нему пример ищет существующий элемент и обновляет его, а если элемент не найден — создает новый.

Обработка идет построчно, одной транзакции нет. Когда пример прерывает цикл по ошибке, элементы, сохраненные до этой строки, остаются в инфоблоке.

Чтобы элемент стал товаром торгового каталога, добавьте товарные параметры через `\Bitrix\Catalog\Model\Product::add()` или `update()`, как в разделе [Изменить товарные параметры](./products-and-offers.md#update-product-parameters). Чтобы загрузить цену, найдите существующую запись по `PRODUCT_ID` и `CATALOG_GROUP_ID` через `\Bitrix\Catalog\Model\Price::getList()`. Если запись есть, вызовите `update()`, если нет — `add()`. Иначе повторный импорт создаст дубли. Пример — в разделе [Изменить цену товара](./availability-prices-subscription.md#update-product-price). Для остатков по складам используйте API складского учета.

### Подготовить мастер импорта

Мастер импорта задает дополнительные параметры шаблона, например тип инфоблока, действие с отсутствующими товарами и путь к файлу данных. Если шаблону не нужны дополнительные параметры, файл `_setup.php` можно не создавать.

Многошаговый мастер импорта использует те же служебные переменные, что и мастер экспорта. Каждый шаг — отдельный запрос, поэтому список полей задавайте в ветке с `$FINITE = true` или передавайте скрытым полем.

-  `$STEP` — текущий шаг мастера.

-  `$FINITE` — признак последнего шага. Установите `true`, чтобы система передала управление шаблону импорта или сохранению профиля.

-  `$SETUP_FIELDS_LIST` — список имен переменных, которые установил мастер. Имена разделяют запятыми.

-  `$SETUP_PROFILE_NAME` — название профиля. Переменная нужна, если действие мастера создает, изменяет или копирует профиль импорта, то есть при `IMPORT_SETUP`, `IMPORT_EDIT` и `IMPORT_COPY`.

Действие мастера импорта приходит в переменной `$ACTION`:

-  `IMPORT_SETUP` — создать профиль импорта,

-  `IMPORT_EDIT` — изменить профиль импорта,

-  `IMPORT_COPY` — скопировать профиль импорта,

-  `IMPORT` — запустить импорт по профилю.

Минимальная логика мастера импорта может проверять файл данных и передавать в профиль список переменных:

```php
<?php

$errorMessage = '';
$STEP = (int)$STEP;

if ($STEP === 1 && in_array($ACTION, ['IMPORT_EDIT', 'IMPORT_COPY'], true))
{
    $IBLOCK_ID = $arOldSetupVars['IBLOCK_ID'] ?? 0;
    $URL_DATA_FILE = $arOldSetupVars['URL_DATA_FILE'] ?? '';
    $SETUP_PROFILE_NAME = $arOldSetupVars['SETUP_PROFILE_NAME'] ?? '';
}

if ($STEP > 1)
{
    $IBLOCK_ID = (int)($IBLOCK_ID ?? 0);

    if ($IBLOCK_ID <= 0)
    {
        $errorMessage .= 'Инфоблок не выбран.<br>';
    }

    if ((string)($URL_DATA_FILE ?? '') === '')
    {
        $errorMessage .= 'Не указан файл импорта.<br>';
    }

    if (
        in_array($ACTION, ['IMPORT_SETUP', 'IMPORT_EDIT', 'IMPORT_COPY'], true)
        && (string)($SETUP_PROFILE_NAME ?? '') === ''
    )
    {
        $errorMessage .= 'Не указано имя профиля.<br>';
    }

    if ($errorMessage !== '')
    {
        $STEP = 1;
    }
}

if ($STEP === 2)
{
    $SETUP_FIELDS_LIST = 'IBLOCK_ID,URL_DATA_FILE';
    $FINITE = true;
}
?>
```

После этого кода в том же файле `furniture_csv_setup.php` выведите форму. Возьмите [форму мастера экспорта](#setup-form), замените поле `SETUP_FILE_NAME` на `URL_DATA_FILE`, а его подпись — на «Файл импорта». Остальные поля не меняйте, действие импорта страница передаст в `$ACTION`.

### Создать профиль импорта {#create-import-profile}

Профиль импорта можно создать методом `CCatalogImport::Add`. Параметры и логика совпадают [с экспортом](#create-export-profile).

В примере `$productIblockId` — идентификатор инфоблока каталога. В `SETUP_VARS` передайте его через `IBLOCK_ID`, а путь к файлу данных — через `URL_DATA_FILE`.

```php
$importProfileId = \CCatalogImport::Add([
    'FILE_NAME'       => 'furniture_csv',
    'NAME'            => 'Импорт мебели из CSV',
    'IN_MENU'         => 'Y',
    'IN_AGENT'        => 'N',
    'IN_CRON'         => 'N',
    'DEFAULT_PROFILE' => 'N',
    'NEED_EDIT'       => 'N',
    'SETUP_VARS'      => http_build_query([
        'IBLOCK_ID' => $productIblockId,
        'URL_DATA_FILE' => '/upload/import/furniture.csv',
    ]),
]);

if (!$importProfileId)
{
    throw new \RuntimeException('Не удалось создать профиль импорта');
}
```

Метод возвращает идентификатор профиля или `false`. В примере результат сохраняется в `$importProfileId`. Этот идентификатор нужен для запуска, обновления и удаления профиля импорта.

### Запустить импорт по профилю {#run-import-profile}

Запуск выполняет `CCatalogImport::PreGenerateImport()`. В метод передайте идентификатор профиля. `CCatalogImport::Add()` возвращает этот идентификатор, а `CCatalogImport::GetByID()` — массив полей профиля, где идентификатор лежит в поле `ID`. Метод приводит аргумент к целому числу, поэтому массив из `GetByID()` передавать нельзя. От непустого массива приведение дает `1`, и запустится профиль с идентификатором `1`.

Метод подключает шаблон и обновляет дату запуска. Для профиля, у которого `DEFAULT_PROFILE` не равен `Y`, метод разбирает параметры из `SETUP_VARS` и передает их в шаблон.

```php
$agentCall = \CCatalogImport::PreGenerateImport($importProfileId);

if ($agentCall === false)
{
    throw new \RuntimeException('Не удалось запустить импорт по профилю');
}
```

Метод возвращает строку агента или `false` при ошибке запуска. Он тоже не читает `$strImportErrorMessage`, поэтому строку в ответе нельзя считать подтверждением успешной обработки.

После запуска проверьте измененные элементы инфоблока, цены и остатки, если шаблон их обновляет, и журнал ошибок, который ведет шаблон.

Для запуска импорта агентом и через cron действует та же схема, что [для экспорта](#schedule-export). Агент вызывает `CCatalogImport::PreGenerateImport()` с идентификатором профиля, а `cron_frame.php` для импорта лежит в `/bitrix/php_interface/include/catalog_import/`.

### Получить профили импорта {#manage-import-profiles}

Работа с профилями импорта повторяет логику [экспорта](#get-export-profiles). Список профилей возвращает `GetList()`, один профиль — `GetByID()` класса `CCatalogImport`.

```php
$profilesIterator = \CCatalogImport::GetList(
    ['ID' => 'DESC'],
    ['FILE_NAME' => 'furniture_csv']
);

while ($profile = $profilesIterator->Fetch())
{
    echo $profile['ID'] . ': ' . $profile['NAME'] . "\n";
}

$profile = \CCatalogImport::GetByID($importProfileId);
```

В примере `GetList()` выбирает профили импорта с именем шаблона `furniture_csv` и сортирует результат по убыванию `ID`.

`GetList()` возвращает итератор профилей, `GetByID()` — массив полей профиля или `false`, если профиль не найден.

### Обновить профиль импорта {#update-import-profile}

Чтобы изменить профиль импорта, вызовите `CCatalogImport::Update()` с идентификатором профиля и массивом новых значений.

```php
$updatedImportProfileId = \CCatalogImport::Update($importProfileId, [
    'NAME' => 'Импорт мебели из CSV по расписанию',
]);

if (!$updatedImportProfileId)
{
    throw new \RuntimeException('Не удалось обновить профиль импорта');
}
```

Метод возвращает переданный идентификатор, даже если записи с таким идентификатором нет. Проверьте результат через `GetByID()`.

### Удалить профиль импорта {#delete-import-profile}

Чтобы удалить профиль импорта, вызовите `CCatalogImport::Delete()` с его идентификатором.

```php
\CCatalogImport::Delete($importProfileId);
```

Метод возвращает результат запроса на удаление, даже если строк с таким идентификатором не нашлось. Задание cron и агент метод не удаляет. Агент снимется сам при следующем запуске, когда `PreGenerateImport()` вернет `false`.

{% note warning "" %}

`PreGenerateExport()` и `PreGenerateImport()` выполняют PHP-файл шаблона через `include`. Не передавайте в `FILE_NAME` данные из запроса пользователя и не создавайте профиль для непроверенного файла.

{% endnote %}

## Проверить результат

После экспорта проверьте:

-  профиль найден через `CCatalogExport::GetByID()`,

-  файл создан в каталоге, который указан в `SETUP_FILE_NAME`,

-  файл содержит ожидаемые строки и кодировку,

-  в журнале ошибок шаблона нет новых записей.

После импорта проверьте:

-  профиль найден через `CCatalogImport::GetByID()`,

-  элементы инфоблока созданы или обновлены,

-  товарные параметры, цены и остатки изменились, если шаблон их обрабатывает,

-  в журнале ошибок шаблона нет новых записей.

Журнал проверяйте всегда, когда профиль запускают методом, агентом или cron. Ответ метода в этом случае не содержит текста ошибки из `$strExportErrorMessage` и `$strImportErrorMessage`.

```php
$profile = \CCatalogExport::GetByID($exportProfileId);

if (!$profile)
{
    throw new \RuntimeException('Профиль экспорта не найден');
}

$setupVars = [];
parse_str((string)$profile['SETUP_VARS'], $setupVars);
$exportFile = (string)($setupVars['SETUP_FILE_NAME'] ?? '');

if ($exportFile === '' || !is_readable($_SERVER['DOCUMENT_ROOT'] . $exportFile))
{
    throw new \RuntimeException('Файл экспорта не найден');
}

if (filemtime($_SERVER['DOCUMENT_ROOT'] . $exportFile) < $runStartedAt)
{
    throw new \RuntimeException('Файл экспорта не обновлен');
}
```

В примере `$exportProfileId` — идентификатор профиля экспорта, а `$runStartedAt` — время начала запуска в секундах. Сохраните его до вызова `PreGenerateExport()`: `$runStartedAt = time();`. Путь к файлу берется из `SETUP_VARS` профиля, поэтому проверка смотрит на тот файл, который указан в профиле сейчас. Проверка `is_readable()` не отличает новый файл от прошлой выгрузки, поэтому время изменения файла сравнивается со временем запуска.

## Учитывать ограничения

Экспорт и импорт подключают рабочий файл шаблона как PHP-код. Из-за этого шаблон должен быть частью проекта, а не файлом, который загрузил пользователь.

Правила работы с путями к файлам данных:

-  хранить файлы импорта и экспорта в заранее выбранных каталогах, например, `/upload/import/` и `/upload/export/`,

-  не передавать в `FILE_NAME`, `SETUP_FILE_NAME` и `URL_DATA_FILE` значения из запроса без проверки,

-  проверять чтение файла импорта и возможность записи файла экспорта до обработки данных,

-  записывать описание ошибки в `$strExportErrorMessage` или `$strImportErrorMessage`, если входные данные некорректны.

Каталог `/upload/` обычно доступен по прямой ссылке. Если данные закрытые, запретите доступ к каталогам обмена в настройках веб-сервера.

Путь к файлу данных шаблон проверяет сам. Перед сравнением приведите путь к абсолютному виду через `Rel2Abs('/', $path)`, затем проверьте допустимые символы по константе `BX_CATALOG_FILENAME_REG`, расширение `.csv` и только после этого префикс каталога. Проверка префикса без нормализации пропускает путь вида `/upload/export/../../bitrix/php_interface/init.php`, а `fopen()` с режимом `wb` обнуляет такой файл. Каталог для файла создавайте через `CheckDirPath()`, сам `fopen()` каталог не создаст.

Пошаговую загрузку реализует рабочий шаблон `_run.php`, а не мастер. Шаблон сохраняет позицию в файле и служебные переменные, а мастер только собирает настройки профиля. Пошаговая загрузка работает при запуске из административной части. Метод `PreGenerateImport()` определяет константу `CATALOG_LOAD_NO_STEP`, и при запуске методом, агентом или cron файл читается целиком за один проход. Для больших каталогов выносите запуск в cron.

Чтобы административная страница начала следующий шаг импорта, шаблон задает переменные:

-  `$bAllDataLoaded` — признак, что файл прочитан до конца. Тип `bool`, умолчание `true`. Для следующего шага шаблон ставит `false`,

-  `$CUR_FILE_POS` — позиция в файле, с которой начнется следующий шаг. Тип `int`, умолчание `0`. Следующий шаг продолжается, только если значение больше `0`,

-  `$SETUP_VARS_LIST` — строка с именами параметров профиля через запятую, которые нужны на следующем шаге,

-  `$INTERNAL_VARS_LIST` — строка с именами служебных переменных шаблона через запятую.

Страница сохраняет перечисленные переменные и на следующем шаге снова передает их шаблону.

Первый шаг определяйте по `$firstStep` в экспорте и `$bFirstLoadStep` в импорте. На следующих шагах экспорта открывайте файл в режиме дозаписи.

В шаблоне экспорта вместо первых двух переменных используют:

-  `$finalExport` — признак, что выгрузка закончена. Тип `bool`, умолчание `true`. Для следующего шага шаблон ставит `false`,

-  `$CUR_ELEMENT_ID` — идентификатор последнего выгруженного элемента. Тип `int`, умолчание `0`. Следующий шаг продолжается, только если значение больше `0`.

Пошаговый экспорт отключайте по двум константам. `CATALOG_EXPORT_NO_STEP` определяет метод `PreGenerateExport()`, а `BX_CAT_CRON` — скрипт `cron_frame.php`. В cron первой константы нет. Если проверить только ее, шаблон остановится после первого шага, и файл останется неполным.

Условие отключения шагов в шаблоне экспорта:

```php
if (defined('CATALOG_EXPORT_NO_STEP') || defined('BX_CAT_CRON'))
{
    $finalExport = true;
}
```

## Продолжить изучение

-  [Работа с товарами и торговыми предложениями](./products-and-offers.md)

-  [Базовые настройки каталога](./catalog-settings.md)

-  [Доступность, цены и подписка](./availability-prices-subscription.md)

-  [Складской учет](./inventory-management.md)
