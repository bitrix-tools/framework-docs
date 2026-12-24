---
title: Загрузчик файлов ui.uploader
description: 'Загрузчик файлов ui.uploader: серверный контроллер UploaderController, ограничения Configuration, виджет TileWidget в форме, скрытые поля с идентификаторами загрузок, сохранение файлов через getPendingFiles и makePersistent, события и ошибки загрузки, показ и редактирование сохраненных файлов, компактный виджет StackWidget, подпись списка файлов fieldLabel и изменение файлов без объявлений для скринридера через runQuietly.'
---

Расширение `ui.uploader` загружает файлы на сервер. Пользователь выбирает или перетаскивает файлы, а загрузчик отправляет их частями и показывает ход загрузки. Сервер принимает файлы через контроллер, который проверяет права и ограничения.

Загрузчик состоит из нескольких расширений:

-  `ui.uploader.core` — класс `Uploader` для [загрузки без готового интерфейса](#own-interface),

-  `ui.uploader.tile-widget` — виджет `TileWidget` с областью для перетаскивания и списком файлов плитками с превью,

-  `ui.uploader.stack-widget` — виджет `StackWidget` в виде компактной кнопки со стопкой загруженных файлов.

Серверная часть — классы пространства имен `Bitrix\UI\FileUploader` модуля `ui`.

В продукте есть и другие механизмы загрузки — компонент `bitrix:main.file.input` и класс `FileInput`. Пометок устаревания у них нет, все механизмы работают. Выберите механизм по задаче:

-  `ui.uploader` — когда права на загрузку и просмотр файлов нужно проверять своим кодом в контроллере, который решает, кто загружает файлы и какие сохраненные файлы видит пользователь,

-  `bitrix:main.file.input` — когда нужно поле для публичной части, которое при загрузке сохраняет файл методом `CFile::SaveFile()` и возвращает в форму готовый идентификатор,

-  `FileInput` — когда поле выводится в административном разделе.

Подробнее — в статьях [Загрузка файлов Uploader](./uploader.md) и [Поле выбора файлов FileInput](./file-input.md).

## Порядок работы загрузчика

Сценарий загрузки файлов в форму состоит из четырех шагов.

1. Разработчик создает в своем модуле класс контроллера. Контроллер решает, кто может загружать файлы, и задает ограничения на размер и типы файлов.

2. Разработчик выводит на странице виджет с именем контроллера. Пока пользователь заполняет форму, виджет загружает выбранные файлы на сервер во временное хранилище.

3. Для каждого загруженного файла виджет добавляет в форму скрытое поле с идентификатором временного файла.

4. При отправке формы серверный код получает эти идентификаторы, проверяет их и сохраняет файлы методом `makePersistent()`.

{% note warning "" %}

Временный файл, который не сохранили методом `makePersistent()`, система удаляет не раньше чем через сутки после начала загрузки. Если обработчик формы не вызовет `makePersistent()`, файл пропадет.

{% endnote %}

## Создать контроллер

Класс контроллера лежит в [вашем модуле](../get-started/create-module.md), наследует `Bitrix\UI\FileUploader\UploaderController` и реализует шесть методов.

| Метод | Что возвращает или делает |
|---|---|
| `isAvailable()` | `true`, если контроллер можно использовать. При `false` загрузчик отказывает во всех запросах |
| `getConfiguration()` | Объект `Configuration` с ограничениями на файлы |
| `canUpload()` | `true`, если текущий пользователь может загружать файлы |
| `canView()` | `true`, если пользователь может просматривать уже сохраненные файлы. Подробнее — в разделе [Показать сохраненные файлы](#pokazat-sohranennye-fajly) |
| `verifyFileOwner($files)` | Помечает сохраненные файлы, к которым у пользователя есть доступ |
| `canRemove()` | Разрешает запрос удаления сохраненных файлов. Сейчас загрузчик сохраненные файлы не удаляет. Виджет такие запросы не отправляет, а удалять файл должен обработчик формы |

Конструктор принимает массив параметров из `controllerOptions` виджета. Метод `getOption($name, $default)` возвращает параметр по имени. Проверяйте параметры в конструкторе, потому что они приходят из браузера.

**Пример.** Контроллер загрузки фотографий единиц измерения в модуле `my.module`. Загружать можно только картинки размером до 5 Мб. Конструктор приводит параметр `unitId` из виджета к целому числу. Функция `canEditUnit()` относится к коду приложения и проверяет, может ли текущий пользователь изменять единицу измерения. Объявите ее в коде, который подключается вместе с модулем, например в файле `include.php` модуля: контроллер вызывает ее и при загрузке файла, и в обработчике формы.

```php
<?php

namespace My\Module\FileUploader;

use Bitrix\Main\Engine\CurrentUser;
use Bitrix\UI\FileUploader\Configuration;
use Bitrix\UI\FileUploader\FileOwnershipCollection;
use Bitrix\UI\FileUploader\UploaderController;

class UnitPhotoController extends UploaderController
{
    public function __construct(array $options)
    {
        $options['unitId'] = (int)($options['unitId'] ?? 0);

        parent::__construct($options);
    }

    public function isAvailable(): bool
    {
        return CurrentUser::get()->getId() > 0;
    }

    public function getConfiguration(): Configuration
    {
        return (new Configuration())
            ->acceptOnlyImages()
            ->setMaxFileSize(5 * 1024 * 1024)
        ;
    }

    public function canUpload(): bool
    {
        // unitId пришел из браузера, поэтому проверяем доступ к объекту
        return canEditUnit($this->getOption('unitId'));
    }

    public function canView(): bool
    {
        return false;
    }

    public function verifyFileOwner(FileOwnershipCollection $files): void
    {
    }

    public function canRemove(): bool
    {
        return false;
    }
}
```

Сохраните класс в файле `/local/modules/my.module/lib/FileUploader/UnitPhotoController.php`, чтобы его нашел автозагрузчик. Как устроен автозагрузчик, описано в статье [Автозагрузка классов](../framework/autoloading.md).

Конструктор базового класса `UploaderController` защищенный. Объявите в своем контроллере публичный конструктор, как в примере выше, иначе загрузчик не сможет создать объект.

{% note warning "" %}

Загрузчик подключает модуль контроллера, только если модуль установлен и разрешил использовать свои контроллеры в файле `.settings.php`. Без этой настройки загрузчик не найдет контроллер.

{% endnote %}

**Пример.** Файл `/local/modules/my.module/.settings.php` разрешает загрузчику подключать контроллеры модуля.

```php
<?php

return [
    'ui.uploader' => [
        'value' => [
            'allowUseControllers' => true,
        ],
        'readonly' => true,
    ],
];
```

### Задать ограничения

Объект `Configuration` задает ограничения, которые сервер проверяет при каждой загрузке. Методы возвращают сам объект, поэтому их можно вызывать цепочкой. Основные методы:

-  `setMaxFileSize($bytes)`, `setMinFileSize($bytes)` — максимальный и минимальный размер файла в байтах,

-  `setAcceptedFileTypes($types)` — допустимые типы в виде расширений с точкой или MIME-типов, например `['.pdf', '.docx', 'image/*']`,

-  `acceptOnlyImages()` — разрешение загружать только картинки,

-  `setImageMaxWidth($width)`, `setImageMaxHeight($height)`, `setImageMinWidth($width)`, `setImageMinHeight($height)` — ограничения размеров картинки в пикселях,

-  `setImageMaxFileSize($bytes)` — максимальный размер файла картинки.

Без настройки и браузер, и сервер принимают файлы до 256 Мб, картинки — до 48 Мб и до 7000 пикселей по каждой стороне.

Метод `acceptOnlyImages()` записывает в список допустимых типов расширения картинок. Метод `setAcceptedFileTypes()` заменяет этот список и снимает разрешение только для картинок. Поэтому действует тот из двух методов, который вызван последним.

Числа файлов сервер не ограничивает. Число файлов в браузере ограничивает параметр загрузчика `maxFileCount`. Если предел обязателен, проверьте число файлов в обработчике формы.

Настройки PHP не ограничивают размер файла. Загрузчик отправляет файл частями, а параметры `upload_max_filesize` и `post_max_size` ограничивают размер одной части.

### Получить имя контроллера

Виджет обращается к контроллеру по имени, которое загрузчик строит из полного имени класса.

-  Для класса партнерского модуля имя начинается с кода партнера и двоеточия. Класс `My\Module\FileUploader\UnitPhotoController` модуля `my.module` получает имя `my:module.fileUploader.unitPhotoController`.

-  Для класса модуля Bitrix Framework префикса нет. Класс `Bitrix\Tasks\FileUploader\TaskController` получает имя `tasks.fileUploader.taskController`.

Части пространства имен после модуля переходят в имя через точку. Регистр первой буквы в частях имени не важен, потому что загрузчик делает ее заглавной, когда ищет класс.

## Вывести виджет в форме

Создайте экземпляр `TileWidget` и вставьте его в форму методом `renderTo(node)`. Первый аргумент конструктора — параметры загрузчика, второй — параметры виджета.

Перед этим загрузите расширение `ui.uploader.tile-widget` в PHP-коде страницы.

```php
\Bitrix\Main\UI\Extension::load('ui.uploader.tile-widget');
```

В модульном JavaScript импортируйте класс из `ui.uploader.tile-widget`. Вне модульного JavaScript он доступен как `BX.UI.Uploader.TileWidget`.

**Пример.** Форма единицы измерения с виджетом загрузки фотографий. Виджет добавляет в форму скрытые поля `UNIT_PHOTOS[]` с идентификаторами загруженных файлов.

```php
<?php
\Bitrix\Main\UI\Extension::load('ui.uploader.tile-widget');
?>
<form id="unit-form" method="post" action="/local/unit/save.php">
    <?= bitrix_sessid_post() ?>
    <input type="hidden" name="UNIT_ID" value="42">
    <div id="unit-photos"></div>
    <button id="unit-submit" type="submit">Сохранить</button>
</form>

<script>
BX.ready(() => {
    const widget = new BX.UI.Uploader.TileWidget({
        controller: 'my:module.fileUploader.unitPhotoController',
        controllerOptions: {
            unitId: 42,
        },
        multiple: true,
        maxFileCount: 5,
        acceptOnlyImages: true,
        maxFileSize: 5 * 1024 * 1024,
        hiddenFieldName: 'UNIT_PHOTOS',
        hiddenFieldsContainer: BX('unit-form'),
    });

    widget.renderTo(BX('unit-photos'));
});
</script>
```

Пока файлов нет, виджет выводит область, на которую пользователь перетаскивает файлы.

![](./_images/ui-uploader.png){width=591px height=72px}

Скрытое поле получает имя из `hiddenFieldName`. Если включен `multiple`, виджет добавляет к имени квадратные скобки, и сервер получает массив. Без `hiddenFieldsContainer` виджет не создает скрытые поля.

### Параметры загрузчика

Все параметры необязательны, но без `controller` загрузчик не может отправить файл на сервер.

| Параметр | Тип | Описание |
|---|---|---|
| `controller` | `string` | Имя серверного контроллера |
| `controllerOptions` | `object` | Параметры, которые получит конструктор контроллера |
| `multiple` | `boolean` | Разрешает выбрать несколько файлов. По умолчанию `false` |
| `maxFileCount` | `number` | Максимальное число файлов. Работает при `multiple: true`. Если пользователь выбрал больше, загрузчик не добавит ни одного файла из этого выбора и вызовет событие `onError` |
| `autoUpload` | `boolean` | Загружает файл сразу после выбора. По умолчанию `true`. При `false` загрузку выбранных файлов запускает метод [`start()`](#manage-files) загрузчика |
| `hiddenFieldName` | `string` | Имя скрытого поля формы. По умолчанию `file` |
| `hiddenFieldsContainer` | `HTMLElement`, `string` | Элемент или CSS-селектор, например `'#unit-form'`, куда виджет добавляет скрытые поля. Обычно это сама форма |
| `assignServerFile` | `boolean` | Добавляет скрытые поля для сохраненных файлов из `files`. По умолчанию `true`. Подробнее — в разделе [Обновить файлы при редактировании](#obnovit-fajly-pri-redaktirovanii) |
| `files` | `number[]`, `string[]` | Идентификаторы файлов, которые нужно показать сразу: числовые идентификаторы сохраненных файлов, например `[15, 16]`, или идентификаторы временных файлов. Подробнее — в разделе [Показать сохраненные файлы](#pokazat-sohranennye-fajly) |
| `maxFileSize`, `minFileSize` | `number` | Максимальный и минимальный размер файла в байтах. По умолчанию максимум — 256 Мб |
| `imageMaxFileSize`, `imageMinFileSize` | `number` | Максимальный и минимальный размер файла картинки в байтах. По умолчанию максимум — 48 Мб |
| `imageMaxWidth`, `imageMaxHeight` | `number` | Максимальные ширина и высота картинки в пикселях. По умолчанию 7000 |
| `imageMinWidth`, `imageMinHeight` | `number` | Минимальные ширина и высота картинки в пикселях |
| `acceptedFileTypes` | `string`, `string[]` | Допустимые расширения и MIME-типы |
| `acceptOnlyImages` | `boolean` | Разрешает только картинки |
| `events` | `object` | Обработчики событий загрузчика |

Браузер проверяет ограничения из параметров загрузчика до отправки файла. Пользователь может обойти браузерную проверку, поэтому обязательные ограничения задавайте в методе `getConfiguration()` контроллера — их проверяет сервер. Ограничения контроллера браузер не получает. Повторите их в параметрах загрузчика, чтобы пользователь видел ошибку до отправки файла.

### Параметры виджета TileWidget {#widget-options}

Второй аргумент конструктора `TileWidget` настраивает интерфейс виджета. Все параметры необязательны.

| Параметр | Тип | Описание |
|---|---|---|
| `readonly` | `boolean` | Убирает с плиток кнопку и пункт меню для удаления файла. Область выбора файлов остается, ее скрывает `hideDropArea`. По умолчанию `false` |
| `hideDropArea` | `boolean` | Скрывает область выбора файлов. По умолчанию `false` |
| `enableDropzone` | `boolean` | Разрешает перетаскивать файлы на виджет. По умолчанию `true` |
| `compact` | `boolean` | Уменьшает плитки. По умолчанию `false` |
| `autoCollapse` | `boolean` | Сворачивает длинный список файлов. По умолчанию `true`, если виджет выведен с файлами из `files`, иначе `false` |
| `showItemMenuButton` | `boolean` | Показывает на плитке кнопку меню файла. По умолчанию `true` |
| `showSettingsButton` | `boolean` | Показывает кнопку настроек в области выбора файлов. Нажатие вызывает событие `SettingsButton:onClick`. По умолчанию `false` |
| `insertIntoText` | `boolean` | Добавляет на плитку кнопку вставки файла в текст. Нажатие вызывает событие `onInsertIntoText`. По умолчанию `false` |
| `fieldLabel` | `string` | Подпись поля для скринридера. Подробнее — в разделе [Подписать список файлов](#podpisat-spisok-fajlov) |
| `events` | `object` | Обработчики событий виджета `SettingsButton:onClick` и `onInsertIntoText`. События загрузки передавайте в `events` первого аргумента |

**Пример.** Виджет только показывает сохраненные файлы: удалить их или добавить новые нельзя. Контроллер должен разрешить просмотр, как в разделе [Показать сохраненные файлы](#pokazat-sohranennye-fajly). Если файлы смотрят и те, кто не может их изменять, проверяйте в методе `canView()` право на просмотр, а не на изменение.

```js
const viewWidget = new BX.UI.Uploader.TileWidget(
    {
        controller: 'my:module.fileUploader.unitPhotoController',
        controllerOptions: {
            unitId: 42,
        },
        multiple: true,
        files: [15, 16],
    },
    {
        readonly: true,
        hideDropArea: true,
        enableDropzone: false,
    },
);

viewWidget.renderTo(BX('unit-photos-view'));
```

### Показать ошибку проверки

Если файл не прошел проверку, плитка показывает статус «Ошибка». Причину ошибки виджет выводит во всплывающей подсказке, когда пользователь наводит указатель на плитку. На снимке — текстовый файл при включенном `acceptOnlyImages`.

![](./_images/ui-uploader-3.png){width=591px height=216px}

### Вывести компактный виджет StackWidget {#stack-widget}

`StackWidget` занимает место одной кнопки. После загрузки он показывает стопку файлов, а по нажатию открывает окно со списком. Параметры загрузчика, события и скрытые поля у него такие же, как у `TileWidget`.

Загрузите расширение `ui.uploader.stack-widget`.

```php
\Bitrix\Main\UI\Extension::load('ui.uploader.stack-widget');
```

Во втором аргументе конструктора передайте размер `size`. Без него виджет выводится без нужных стилей. Размеры — `large`, `medium`, `small` и `tiny` от большего к меньшему. Те же значения есть в константах `BX.UI.Uploader.StackWidgetSize`.

**Пример.** Компактное поле загрузки фотографий.

```js
const stackWidget = new BX.UI.Uploader.StackWidget(
    {
        controller: 'my:module.fileUploader.unitPhotoController',
        controllerOptions: {
            unitId: 42,
        },
        multiple: true,
        hiddenFieldName: 'UNIT_PHOTOS',
        hiddenFieldsContainer: BX('unit-form'),
    },
    {
        size: BX.UI.Uploader.StackWidgetSize.MEDIUM,
    },
);

stackWidget.renderTo(BX('unit-photos'));
```

## Управлять файлами из кода {#manage-files}

Метод `getUploader()` виджета возвращает объект загрузчика. Основные методы загрузчика:

-  `getFiles()` — возвращает массив файлов в списке,

-  `getFile(id)` — возвращает файл по идентификатору из метода файла `getId()` или `null`,

-  `addFiles(files)` — добавляет файлы, например массив объектов `File`,

-  `removeFile(file)` — убирает из списка один файл, принимает объект файла или его идентификатор из `getId()`,

-  `removeFiles()` — убирает все файлы,

-  `start()` — загружает выбранные файлы при `autoUpload: false`,

-  `isInProgress()` — возвращает `true`, пока файлы загружаются.

Вместе с файлом исчезает его скрытое поле. Новый файл загрузчик удаляет и с сервера, а сохраненный файл остается, и удалить его должен обработчик формы.

**Пример.** Код убирает из списка новые файлы, которые не загрузились. Сохраненные файлы с ошибкой он оставляет: у них метод `getServerFileId()` возвращает число. Если убрать такой файл в форме редактирования, обработчик формы его удалит. Метод файла `isFailed()` возвращает `true`, если файл не прошел проверку, не загрузился или сервер не отдал его данные.

```js
const uploader = widget.getUploader();

uploader.getFiles().forEach((file) => {
    if (file.isFailed() && !BX.Type.isNumber(file.getServerFileId()))
    {
        uploader.removeFile(file);
    }
});
```

### Загрузить файлы без виджета {#own-interface}

Если вам нужен свой интерфейс, загрузите расширение `ui.uploader.core` и создайте объект `BX.UI.Uploader.Uploader`. Он принимает [параметры загрузчика](#parametry-zagruzchika), сам создает скрытые поля и вызывает те же события, что и виджет. Список файлов и ошибки выводит ваш код.

Элемент, который открывает окно выбора файлов, передайте в параметре `browseElement`, область для перетаскивания — в параметре `dropElement`.

**Пример.** Кнопка открывает окно выбора файлов, а код выводит имена загруженных файлов и тексты ошибок.

```php
<?php
\Bitrix\Main\UI\Extension::load('ui.uploader.core');
?>
<form id="unit-form" method="post" action="/local/unit/save.php">
    <?= bitrix_sessid_post() ?>
    <input type="hidden" name="UNIT_ID" value="42">
    <button id="unit-browse" type="button">Выбрать фотографии</button>
    <ul id="unit-files"></ul>
    <button type="submit">Сохранить</button>
</form>

<script>
BX.ready(() => {
    const addLine = (text) => {
        const line = document.createElement('li');
        line.textContent = text;
        BX('unit-files').append(line);
    };

    const uploader = new BX.UI.Uploader.Uploader({
        controller: 'my:module.fileUploader.unitPhotoController',
        controllerOptions: {
            unitId: 42,
        },
        browseElement: BX('unit-browse'),
        multiple: true,
        acceptOnlyImages: true,
        hiddenFieldName: 'UNIT_PHOTOS',
        hiddenFieldsContainer: BX('unit-form'),
        events: {
            'File:onComplete': (event) => {
                addLine(event.getData().file.getName());
            },
            'File:onError': (event) => {
                const { file, error } = event.getData();
                addLine(`${file.getName()}: ${error.getMessage()}`);
            },
        },
    });
});
</script>
```

## Обработать события загрузчика

Объект загрузчика `Uploader` генерирует события загрузки. Подписаться на них можно двумя способами:

-  передать обработчики в параметре `events` первого аргумента конструктора `TileWidget`,

-  получить загрузчик методом `getUploader()` виджета и вызвать у него `subscribe()`.

Параметр `events` во втором аргументе конструктора относится к интерфейсу виджета, например к нажатию кнопки настроек. События загрузки туда не приходят.

| Событие | Когда срабатывает | Данные `event.getData()` |
|---|---|---|
| `File:onAdd` | При добавлении файла в список после проверки | `file`, при ошибке проверки еще `error` |
| `File:onUploadStart` | При начале загрузки файла на сервер | `file` |
| `File:onUploadProgress` | При изменении хода загрузки | `file`, `progress` |
| `File:onComplete` | При готовности файла — новый загружен на сервер, сохраненный получил данные с сервера | `file` |
| `File:onError` | При ошибке проверки, загрузки или удаления файла | `file`, `error` |
| `File:onRemove` | При удалении файла из списка | `file` |
| `onUploadStart` | При начале отправки очереди файлов | Нет |
| `onUploadComplete` | При завершении очереди — все файлы загружены или завершились ошибкой | Нет |
| `onError` | При ошибке загрузчика, например при превышении `maxFileCount` | `error` |

Объект `file` — файл загрузчика. Метод `getName()` возвращает имя файла. Метод `getServerFileId()` возвращает значение для скрытого поля — идентификатор временного файла для нового файла или числовой идентификатор сохраненного. Константы с именами событий собраны в `BX.UI.Uploader.UploaderEvent`.

Скрытое поле нового файла появляется в форме только после того, как файл загрузится на сервер. Если отправить форму раньше, файл до обработчика не дойдет.

**Пример.** Код блокирует кнопку отправки формы, пока загрузчик отправляет файлы, и выводит в консоль имя каждого загруженного файла.

```js
const widget = new BX.UI.Uploader.TileWidget({
    controller: 'my:module.fileUploader.unitPhotoController',
    controllerOptions: {
        unitId: 42,
    },
    multiple: true,
    hiddenFieldName: 'UNIT_PHOTOS',
    hiddenFieldsContainer: BX('unit-form'),
    events: {
        'File:onComplete': (event) => {
            const { file } = event.getData();
            console.log(file.getName());
        },
    },
});

const uploader = widget.getUploader();
uploader.subscribe('onUploadStart', () => {
    BX('unit-submit').disabled = true;
});
uploader.subscribe('onUploadComplete', () => {
    BX('unit-submit').disabled = false;
});

widget.renderTo(BX('unit-photos'));
```

Чтобы обработать ошибку файла в своем коде, подпишитесь на событие `File:onError`. В данных события приходит объект `error` с методами:

-  `getCode()` — возвращает код ошибки,

-  `getMessage()` — возвращает текст для пользователя,

-  `getOrigin()` — возвращает место возникновения ошибки, `server` или `client`.

**Пример.** Обработчик события показывает текст ошибки во всплывающем уведомлении [ui.notification](./ui-notification.md). Разместите код там же, где создан `widget`. Перед этим загрузите на странице расширение `ui.notification`.

```js
widget.getUploader().subscribe('File:onError', (event) => {
    const { error } = event.getData();
    BX.UI.Notification.Center.notify({
        content: BX.Text.encode(error.getMessage()),
    });
});
```

## Сохранить файлы на сервере

Обработчик формы создает загрузчик `Bitrix\UI\FileUploader\Uploader` с тем же контроллером и передает в метод `getPendingFiles()` идентификаторы из скрытых полей. Метод возвращает коллекцию загруженных файлов с методами:

-  `getFileIds()` — возвращает идентификаторы зарегистрированных файлов, с которыми работает `CFile::GetFileArray()`. Их сохраняют в своих данных, например в свойстве элемента.

-  `makePersistent()` — делает файлы постоянными. После вызова они не удаляются автоматически.

-  `remove()` — удаляет файлы, которые не нужно сохранять.

Метод `getPendingFiles()` не вызывает `isAvailable()` и `canUpload()` контроллера. Права на сохранение проверяйте в обработчике формы сами.

Обработчик ниже не подходит для формы редактирования, где виджет показывает сохраненные файлы. Для нее используйте обработчик из раздела [Обновить файлы при редактировании](#obnovit-fajly-pri-redaktirovanii).

**Пример.** Обработчик сохраняет первые фотографии единицы измерения, которая уже есть в базе. Функция `saveUnitPhotos()` относится к коду приложения. Она записывает полный список идентификаторов файлов единицы измерения, а при ошибке записи выбрасывает исключение.

Обработчик — отдельный файл `/local/unit/save.php`, поэтому до остального кода он подключает ядро.

После сохранения обработчик перенаправляет пользователя. Без этого обновление страницы отправит форму еще раз.

```php
<?php

use Bitrix\Main\Application;
use Bitrix\Main\Loader;
use Bitrix\UI\FileUploader\Uploader;
use My\Module\FileUploader\UnitPhotoController;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('ui');
Loader::includeModule('my.module');

$request = Application::getInstance()->getContext()->getRequest();

$unitId = (int)$request->getPost('UNIT_ID');

if ($request->isPost() && check_bitrix_sessid() && canEditUnit($unitId))
{
    $tempFileIds = array_filter((array)$request->getPost('UNIT_PHOTOS'), 'is_string');

    $uploader = new Uploader(new UnitPhotoController(['unitId' => $unitId]));
    $pendingFiles = $uploader->getPendingFiles($tempFileIds);

    $errors = [];
    foreach ($pendingFiles as $pendingFile)
    {
        array_push($errors, ...$pendingFile->getErrors());
    }

    // При ошибке ничего не записываем, иначе потеряем файлы
    if (empty($errors))
    {
        saveUnitPhotos($unitId, $pendingFiles->getFileIds());
        $pendingFiles->makePersistent();

        LocalRedirect('/local/unit/edit.php?id=' . $unitId);
    }

    foreach ($errors as $error)
    {
        echo htmlspecialcharsbx($error->getMessage()), '<br>';
    }
}
else
{
    echo 'Нет доступа или сессия истекла';
}
```

Чтобы после ошибки пользователь не выбирал файлы заново, выведите форму еще раз и передайте в параметр виджета `files` идентификаторы временных файлов, у которых метод `isValid()` вернул `true`. Как проверить каждый файл, описано в разделе [Проверить ошибки на сервере](#check-errors).

Идентификатор временного файла подписан. В подпись входят имя класса контроллера, массив параметров, который конструктор передал в `parent::__construct()`, и сессия пользователя. Подпись перестает совпадать, если:

-  обработчик создает контроллер другого класса,

-  набор параметров отличается ключом, значением или типом, например строкой `'42'` вместо числа `42`,

-  пользователь вышел из системы или сессия сменилась.

Если объекта еще нет в базе, передайте `unitId: 0` в `controllerOptions` и `0` в конструктор контроллера в обработчике. Новый идентификатор используйте только при записи своих данных. Проверка прав в этом случае должна разрешать создание объекта.

Приводите параметры к нужному типу в конструкторе контроллера и создавайте его в обработчике формы с теми же параметрами, что передали в `controllerOptions` виджета.

### Проверить ошибки на сервере {#check-errors}

Метод `getPendingFiles()` возвращает коллекцию, которую можно перебрать в `foreach`. Ключ элемента — переданный идентификатор, значение — объект `PendingFile`. Метод `isValid()` объекта возвращает `false`, если файл не прошел проверку. Метод `getErrors()` возвращает массив объектов `Bitrix\UI\FileUploader\UploaderError` — наследников [`Bitrix\Main\Error`](../api-reference/main/error/index.md) с методами `getCode()` и `getMessage()`.

Метод `getPendingFiles()` помечает файл одной из двух ошибок:

-  `INVALID_SIGNATURE` — подпись не совпала, потому что идентификатор выдан другому контроллеру, с другими параметрами, в другой сессии или это не идентификатор временного файла,

-  `UNKNOWN_TOKEN` — временного файла нет, потому что загрузка не завершена, файл уже сохранен методом `makePersistent()` или его удалила система.

Файл с ошибкой не попадает в `getFileIds()`, и `makePersistent()` его не сохраняет. Повторная отправка той же формы вернет `UNKNOWN_TOKEN`, потому что после `makePersistent()` временного файла больше нет.

**Пример.** Обработчик собирает тексты ошибок, чтобы показать их пользователю, и сохраняет фотографии, только если ошибок нет.

```php
$pendingFiles = $uploader->getPendingFiles($tempFileIds);

$errors = [];
foreach ($pendingFiles as $pendingFile)
{
    if (!$pendingFile->isValid())
    {
        foreach ($pendingFile->getErrors() as $error)
        {
            $errors[] = $error->getCode() . ': ' . $error->getMessage();
        }
    }
}

if (empty($errors))
{
    saveUnitPhotos($unitId, $pendingFiles->getFileIds());
    $pendingFiles->makePersistent();
}
```

Файлы, которые обработчик не сохранил, система удалит сама.

## Показать сохраненные файлы

Чтобы при повторном открытии формы виджет показал уже сохраненные файлы, передайте в параметре `files` массив их числовых идентификаторов. Это те же идентификаторы, что вернул `getFileIds()` при сохранении. Перед показом загрузчик проверяет права двумя методами контроллера.

1. Метод `canView()` должен вернуть `true`.

2. Метод `verifyFileOwner($files)` получает коллекцию запрошенных файлов и должен пометить разрешенные методом `markAsOwn()`. Метод `getId()` элемента коллекции возвращает идентификатор файла.

Если `canView()` вернул `false` или файл не помечен, загрузчик не отдает данные файла. Плитка получает статус ошибки, и скрытое поле для файла не создается.

**Пример.** Контроллер разрешает показать только те файлы, которые записаны в фотографиях своей единицы измерения. Функция `getUnitPhotoIds()` относится к коду приложения и возвращает массив целочисленных идентификаторов файлов единицы измерения. Объявите ее там же, где `canEditUnit()`.

```php
public function canView(): bool
{
    return canEditUnit($this->getOption('unitId'));
}

public function verifyFileOwner(FileOwnershipCollection $files): void
{
    // Идентификаторы файлов, сохраненных у единицы измерения
    $unitFileIds = array_map('intval', getUnitPhotoIds($this->getOption('unitId')));

    foreach ($files as $file)
    {
        if (in_array($file->getId(), $unitFileIds, true))
        {
            $file->markAsOwn();
        }
    }
}
```

**Пример.** Код заменяет скрипт формы из раздела [Вывести виджет в форме](#vyvesti-vidzhet-v-forme) и выводит виджет с сохраненными фотографиями единицы измерения. До него подключите модуль `my.module` и проверьте права пользователя на страницу.

```php
<script>
BX.ready(() => {
    const widget = new BX.UI.Uploader.TileWidget({
        controller: 'my:module.fileUploader.unitPhotoController',
        controllerOptions: {
            unitId: 42,
        },
        multiple: true,
        maxFileCount: 5,
        acceptOnlyImages: true,
        maxFileSize: 5 * 1024 * 1024,
        files: <?= \Bitrix\Main\Web\Json::encode(array_map('intval', getUnitPhotoIds(42))) ?>,
        hiddenFieldName: 'UNIT_PHOTOS',
        hiddenFieldsContainer: BX('unit-form'),
    });

    widget.renderTo(BX('unit-photos'));
});
</script>
```

Сохраненные файлы виджет выводит плитками с превью, без статуса загрузки.

![](./_images/ui-uploader-4.png){width=591px height=216px}

## Обновить файлы при редактировании

Когда форма открывается с сохраненными файлами, в скрытых полях приходят значения двух видов:

-  числовой идентификатор файла — для сохраненного файла, который пользователь оставил,

-  идентификатор временного файла — для нового файла.

Виджет создает скрытое поле сохраненного файла по умолчанию. Параметр загрузчика `assignServerFile: false` его отключает, и тогда форма передает только новые файлы. Если пользователь убрал плитку, ее скрытое поле исчезает, а файл на сервере остается. Удалить его должен обработчик формы.

{% note warning "" %}

Не удаляйте файл только потому, что для него нет скрытого поля. Поля нет и тогда, когда сервер не отдал данные файла или виджет не успел загрузиться. Передавайте идентификаторы файлов, которые пользователь убрал сам, отдельным полем.

{% endnote %}

**Пример.** Когда пользователь убирает сохраненный файл, код добавляет в форму поле `UNIT_PHOTOS_DELETED[]` с идентификатором этого файла. У сохраненного файла идентификатор числовой, у нового — строка. Разместите код там же, где создан `widget`.

Событие приходит и тогда, когда файлы убирает код: методами `removeFile()`, `removeFiles()` или `destroy()`. Не вызывайте их для сохраненных файлов, если форму после этого можно отправить.

```js
widget.getUploader().subscribe('File:onRemove', (event) => {
    const { file } = event.getData();
    const fileId = file.getServerFileId();
    if (!BX.Type.isNumber(fileId))
    {
        return;
    }

    const deletedField = BX.Tag.render`<input type="hidden" name="UNIT_PHOTOS_DELETED[]">`;
    deletedField.value = fileId;
    BX('unit-form').append(deletedField);
});
```

Метод `getPendingFiles()` не обрабатывает числовые идентификаторы и помечает их ошибкой `INVALID_SIGNATURE`. Поэтому обработчик работает в таком порядке:

1. Отбирает файлы на удаление — только те, что принадлежат объекту.

2. Оставляет все остальные сохраненные файлы объекта.

3. Передает в `getPendingFiles()` только идентификаторы временных файлов.

4. Проверяет ошибки новых файлов. Если они есть, ничего не записывает и не удаляет.

5. Сохраняет оставленные и новые файлы, затем удаляет убранные.

**Пример.** Обработчик формы редактирования обновляет фотографии единицы измерения. Поместите его в файл `/local/unit/save.php` вместо обработчика, который сохраняет первые фотографии.

```php
<?php

use Bitrix\Main\Application;
use Bitrix\Main\Loader;
use Bitrix\UI\FileUploader\Uploader;
use My\Module\FileUploader\UnitPhotoController;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('ui');
Loader::includeModule('my.module');

$request = Application::getInstance()->getContext()->getRequest();

$unitId = (int)$request->getPost('UNIT_ID');

if ($request->isPost() && check_bitrix_sessid() && canEditUnit($unitId))
{
    // Идентификаторы файлов, сохраненных у единицы измерения
    $currentFileIds = array_map('intval', getUnitPhotoIds($unitId));

    // Чужие идентификаторы из браузера отбрасываются
    $deletedFileIds = array_intersect(
        $currentFileIds,
        array_map('intval', (array)$request->getPost('UNIT_PHOTOS_DELETED'))
    );
    $keptFileIds = array_values(array_diff($currentFileIds, $deletedFileIds));

    // Числовые идентификаторы принадлежат сохраненным файлам, остальные — новым
    $tempFileIds = array_filter(
        (array)$request->getPost('UNIT_PHOTOS'),
        static fn ($id) => is_string($id) && !is_numeric($id)
    );

    $uploader = new Uploader(new UnitPhotoController(['unitId' => $unitId]));
    $pendingFiles = $uploader->getPendingFiles($tempFileIds);

    $errors = [];
    foreach ($pendingFiles as $pendingFile)
    {
        array_push($errors, ...$pendingFile->getErrors());
    }

    if (empty($errors))
    {
        saveUnitPhotos($unitId, array_merge($keptFileIds, $pendingFiles->getFileIds()));
        $pendingFiles->makePersistent();

        foreach ($deletedFileIds as $fileId)
        {
            \CFile::Delete($fileId);
        }

        LocalRedirect('/local/unit/edit.php?id=' . $unitId);
    }

    foreach ($errors as $error)
    {
        echo htmlspecialcharsbx($error->getMessage()), '<br>';
    }
}
else
{
    echo 'Нет доступа или сессия истекла';
}
```

Если отправить форму до конца загрузки, новые файлы не дойдут до обработчика. Поэтому отменяйте отправку, пока файлы загружаются или среди них есть файл с ошибкой.

**Пример.** Код отменяет отправку формы и показывает [уведомление](./ui-notification.md). Разместите его там же, где создан `widget`, и загрузите на странице расширение `ui.notification`.

```js
BX.bind(BX('unit-form'), 'submit', (event) => {
    const uploader = widget.getUploader();
    const failedFiles = uploader.getFiles().filter((file) => file.isFailed());

    let message = '';
    if (uploader.isInProgress())
    {
        message = 'Дождитесь загрузки файлов';
    }
    else if (failedFiles.some((file) => BX.Type.isNumber(file.getServerFileId())))
    {
        message = 'Не удалось показать сохраненные файлы. Обновите страницу';
    }
    else if (failedFiles.length > 0)
    {
        message = 'Уберите файлы с ошибкой';
    }

    if (message)
    {
        event.preventDefault();
        BX.UI.Notification.Center.notify({
            content: message,
        });
    }
});
```

При `autoUpload: false` сначала вызовите метод `start()` загрузчика и дождитесь события `onUploadComplete`.

## Настроить виджет для скринридера

Виджет `TileWidget` передает скринридеру объявления, когда файл добавлен или удален, когда файл не загрузился и когда загрузчик вернул ошибку.

### Подписать список файлов

По умолчанию виджет дает списку файлов название «Прикрепленные файлы». Если в форме несколько виджетов, названия списков совпадают, и пользователь скринридера не различает поля. Передайте подпись поля в параметре `fieldLabel` второго аргумента конструктора.

**Пример.** Виджет фотографий единицы измерения с подписью поля.

```js
const widget = new BX.UI.Uploader.TileWidget(
    {
        controller: 'my:module.fileUploader.unitPhotoController',
        controllerOptions: {
            unitId: 42,
        },
        multiple: true,
        hiddenFieldName: 'UNIT_PHOTOS',
        hiddenFieldsContainer: BX('unit-form'),
    },
    {
        fieldLabel: 'Фотографии',
    },
);
```

Список файлов получит название «Прикрепленные файлы: Фотографии». Если виджет выведен в режиме только для чтения с параметром виджета `readonly: true`, к названию добавится «только чтение».

В `fieldLabel` передайте видимую подпись поля без отметки обязательности. Пустая строка или строка из пробелов оставляет название по умолчанию.

### Изменить файлы без объявлений

Если код добавляет или удаляет много файлов сразу, виджет объявляет каждый файл отдельно. Чтобы заменить такую серию одним сообщением, выполните действие в методе `runQuietly(action)` виджета, а итог объявите сами методом `announce()` класса [LiveAnnouncer](./a11y/live-announcer.md).

**Пример.** Кнопка очищает виджет и объявляет один итог вместо сообщения о каждом удаленном файле. Добавьте на страницу кнопку и разместите код там же, где создан `widget`. Класс `LiveAnnouncer` доступен вместе с виджетом, загружать его отдельно не нужно.

```html
<button id="unit-photos-clear" type="button">Удалить все фотографии</button>
```

```js
BX.bind(BX('unit-photos-clear'), 'click', () => {
    widget.runQuietly(() => {
        widget.getUploader().removeFiles();
    });

    BX.UI.Accessibility.LiveAnnouncer.announce('Фотографии удалены');
});
```

Без объявлений проходят только файлы, которые добавлены или удалены до возврата из `action`. Если `action` возвращает промис, изменения после его выполнения скринридер объявит как обычно. Ошибки файлов и загрузчика скринридер объявляет и внутри `runQuietly()`.

## Связанные материалы

-  [Загрузка файлов Uploader](./uploader.md)

-  [Поле выбора файлов FileInput](./file-input.md)

-  [Просмотр файлов ui.viewer](./ui-viewer.md)

-  [Текстовый редактор ui.text-editor](./ui-text-editor.md)

-  [Объявления для скринридера LiveAnnouncer](./a11y/live-announcer.md)

-  [Автозагрузка классов](../framework/autoloading.md)
