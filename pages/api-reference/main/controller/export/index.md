---
title: Export — контроллер пошаговой выгрузки списка
description: Класс Bitrix\Main\Controller\Export — основа контроллера, который пошагово выгружает список в файл CSV или Excel. Данные выгрузки формирует компонент, контроллер вызывает его по страницам, собирает файл и отдает ссылку на скачивание.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Controller`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Export` — основа контроллера, который пошагово выгружает список в файл CSV или Excel. Запросы к контроллеру отправляет расширение [ui.stepprocessing](../../../../ui/ui-stepprocessing.md). Расширение повторяет вызов действия [dispatcher](dispatcher-action.md), пока выгрузка не завершится, и показывает пользователю ход выгрузки и кнопку скачивания.

Данные выгрузки формирует компонент, а не контроллер. Контроллер подключает компонент по страницам и собирает его вывод в файл, требования к компоненту — в разделе [Подготовить компонент выгрузки](#component). Когда файл готов, контроллер отдает ссылку на действие [download](download-action.md).

Если установлен модуль `clouds` и для файла нашлось облачное хранилище, контроллер загружает файл в хранилище и отдает ссылку на файл в нем.

## Как объявить свой контроллер {#extend}

Наследник задает модуль в защищенном свойстве `$module`. Без него контроллер отвечает ошибкой `Module Id property is not filled.`. Модуль из свойства контроллер подключает перед каждым действием.

Остальное наследник переопределяет при необходимости:

- `getRowsPerPage(): int` — число строк, которое компонент выгружает за одну страницу. По умолчанию возвращает значение константы `ROWS_PER_PAGE`, то есть `100`,
- `getDefaultPreFilters()` — фильтры действий из [Controller](../../engine/controller/index.md), например проверка доступа к инструменту модуля.

**Пример.** Контроллер `Export` модуля `my.content` выгружает списки модуля. Класс лежит в пространстве имен из ключа `defaultNamespace` секции `controllers` файла `.settings.php` модуля, поэтому расширение вызывает его по имени `my:content.Export`. Подробнее — в статье [Контроллеры](../../../../framework/controllers.md):

```php
<?php
namespace My\Content\Infrastructure\Controller\Ajax;

use Bitrix\Main;

class Export extends Main\Controller\Export
{
    protected $module = 'my.content';
}
```

### Подготовить компонент выгрузки {#component}

Контроллер подключает компонент из запроса шаблоном по умолчанию. Компонент получает подписанные параметры из запроса и параметры шага.

| Параметр компонента | Что содержит |
| --- | --- |
| `STEXPORT_MODE` | Значение `Y`. По нему компонент отличает выгрузку от обычного вывода |
| `EXPORT_TYPE` | Формат файла — `csv` или `excel` |
| `STEXPORT_PAGE_SIZE` | Число строк на странице из `getRowsPerPage` |
| `PAGE_NUMBER` | Номер страницы, начиная с `1` |
| `STEXPORT_TOTAL_ITEMS` | Общее число строк из результата первой страницы. На первой странице — `0` |
| `STEXPORT_LAST_EXPORTED_ID` | Последнее значение `LAST_EXPORTED_ID`, которое вернул компонент. Пока компонент его не возвращал — `-1` |
| `STEXPORT_INITIAL_OPTIONS` | Значение POST-параметра `INITIAL_OPTIONS` запроса, если он передан |

Компонент выводит строки файла в стандартный вывод и возвращает массив.

| Ключ результата | Что содержит |
| --- | --- |
| `PROCESSED_ITEMS` | Число строк, которые компонент вывел на этой странице. Если ключа нет или он равен `0`, контроллер завершает выгрузку |
| `TOTAL_ITEMS` | Общее число строк. Контроллер читает ключ только на первой странице. Если ключа нет или он равен `0`, контроллер завершает выгрузку без файла |
| `LAST_EXPORTED_ID` | Идентификатор последней выгруженной строки. Контроллер передает его в следующую страницу |
| `ERROR` | Текст ошибки. Если ключ есть, контроллер добавляет ошибку и прекращает шаг |

Перед выводом первой страницы контроллер записывает в файл метку UTF-8 BOM.

### Подписать параметры компонента {#sign}

Компонент и его параметры приходят в запросе. Контроллер принимает только параметры, которые подписал метод [signExportParameters](sign-export-parameters.md) того же контроллера для того же имени компонента. Если подпись не подходит, действия `dispatcher` и `export` отвечают ошибкой `Component name is not allowed.`.

**Пример.** Шаблон компонента списка подписывает параметры компонента выгрузки `my:content.export` и передает их в параметры процесса [ui.stepprocessing](../../../../ui/ui-stepprocessing.md):

```php
<?php
use My\Content\Infrastructure\Controller\Ajax\Export;

$componentName = 'my:content.export';

$exportParams = [
    'id' => 'my_content_export',
    'controller' => 'my:content.Export',
    'queue' => [
        ['action' => 'dispatcher'],
    ],
    'params' => [
        'EXPORT_TYPE' => 'csv',
        'COMPONENT_NAME' => $componentName,
        'signedParameters' => Export::signExportParameters($componentName, ['IBLOCK_ID' => 3]),
    ],
];
```

Имя компонента в `COMPONENT_NAME` должно совпадать со строкой, которую получил `signExportParameters`. Параметр `PROCESS_TOKEN` расширение добавляет само.

## Методы класса {#methods}

Действия класса вызывает расширение `ui.stepprocessing` через `BX.ajax.runAction`. Действие `download` открывает пользователь по ссылке из ответа. Из PHP действия не вызывают. Методы `signExportParameters` и `getExportControllerIdentity` статические, их вызывают из PHP.

| Метод | Описание | С версии |
| --- | --- | --- |
| [dispatcherAction](dispatcher-action.md) | Выбирает следующий шаг выгрузки и выполняет его | |
| [exportAction](export-action.md) | Выгружает очередные страницы компонента во временный файл | |
| [uploadAction](upload-action.md) | Загружает часть файла в облачное хранилище | |
| [finishAction](finish-action.md) | Завершает выгрузку и возвращает ссылку на файл | |
| [purgeAction](purge-action.md) | Удаляет устаревшие файлы выгрузки из облачного хранилища и завершает выгрузку | |
| [downloadAction](download-action.md) | Отдает готовый файл из временного каталога | |
| [cancelAction](cancel-action.md) | Прерывает выгрузку и удаляет файлы | |
| [clearAction](clear-action.md) | Сбрасывает выгрузку после скачивания файла | |
| [signExportParameters](sign-export-parameters.md) | Подписывает параметры компонента для этого контроллера | |
| [getExportControllerIdentity](get-export-controller-identity.md) | Возвращает идентификатор контроллера, к которому привязана подпись | |

## Ответ действий {#response}

Действия возвращают массив, который читает расширение `ui.stepprocessing`. Действия `cancel` и `clear` возвращают только ключи `STATUS` и `SUMMARY_HTML`.

| Ключ | Что содержит |
| --- | --- |
| `STATUS` | `PROGRESS`, если выгрузка продолжается, `COMPLETED`, если завершена. Значения хранят константы `STATUS_PROGRESS` и `STATUS_COMPLETED` |
| `PROCESSED_ITEMS` | Число выгруженных строк |
| `TOTAL_ITEMS` | Общее число строк |
| `UPLOADED_PART` | Число частей файла, загруженных в облачное хранилище |
| `UPLOADED_SIZE` | Размер загруженной в хранилище части в байтах |
| `UPLOADED_SIZE_FORMAT` | Тот же размер в виде строки с единицей измерения |
| `FILE_SIZE_FORMAT` | Размер файла в виде строки |
| `SUMMARY_HTML` | Текст о ходе выгрузки в HTML |
| `DOWNLOAD_LINK` | Ссылка на файл. Есть только в ответе завершенной выгрузки |
| `FILE_NAME` | Имя файла. Есть только вместе с `DOWNLOAD_LINK` |
| `DOWNLOAD_LINK_NAME` | Подпись кнопки скачивания. Есть только вместе с `DOWNLOAD_LINK` |
| `CLEAR_LINK_NAME` | Подпись кнопки удаления файла. Есть только вместе с `DOWNLOAD_LINK` |

Если запрос не прошел проверку, действие не выполняется, а ответ содержит ошибку. Контроллер проверяет, что модуль из `$module` задан и подключен, параметр `EXPORT_TYPE` равен `csv` или `excel`, а параметр `PROCESS_TOKEN` не пустая строка.

## Константы {#constants}

| Константа | Значение | Назначение |
| --- | --- | --- |
| `EXPORT_TYPE_CSV` | `csv` | Формат файла CSV |
| `EXPORT_TYPE_EXCEL` | `excel` | Формат файла Excel, файл получает расширение `xls` |
| `STATUS_PROGRESS` | `PROGRESS` | Выгрузка продолжается |
| `STATUS_COMPLETED` | `COMPLETED` | Выгрузка завершена |
| `ROWS_PER_PAGE` | `100` | Число строк на странице компонента по умолчанию |

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\Engine\Controller](../../engine/controller/index.md).

### Реализация методов базового класса {#implemented-methods}

| Метод | Особенность реализации |
| --- | --- |
| [configureActions](../../engine/controller/configure-actions.md) | Снимает с действия `download` фильтр `Csrf`, поэтому ссылка на файл работает без параметра `sessid` |

Остальные public-методы контроллера работают как в родителе.

## Смотрите также

- [Пошаговое выполнение ui.stepprocessing](../../../../ui/ui-stepprocessing.md)
- [Контроллеры](../../../../framework/controllers.md)
- [Controller](../../engine/controller/index.md)
