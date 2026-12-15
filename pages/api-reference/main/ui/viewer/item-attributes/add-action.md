---
title: Добавить действие с файлом ItemAttributes::addAction
description: Метод ItemAttributes::addAction добавляет действие, которое просмотрщик показывает в меню файла, например удаление или сведения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::addAction` добавляет действие с файлом. При выводе все действия попадают в атрибут `data-actions`. Просмотрщик показывает их в порядке добавления в меню, которое находится в шапке окна.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function addAction(array $action)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| action\* | `array` | Задает описание действия |

Основные ключи описания:

| Ключ | Описание |
| --- | --- |
| `type` | Тип действия. Для `download`, `edit`, `share`, `print`, `info` и `delete` просмотрщик сам подставляет текст |
| `id` | Идентификатор действия. По умолчанию просмотрщик берет значение `type` |
| `text` | Текст пункта меню |
| `action` | Имя функции-обработчика на JavaScript. Функция получает объект файла, данные из `params` и дополнительные параметры вызова |
| `params` | Данные для обработчика |
| `href` | Адрес перехода. Не задавайте его вместе с `action`, иначе пункт меню откроет адрес и не вызовет обработчик |
| `extension` | JS-расширение с обработчиком или массив расширений. Просмотрщик загружает их перед показом файла |

{% note warning "" %}

Просмотрщик выполняет строку из ключа `action` как код JavaScript. Не подставляйте данные пользователя в ключи `action`, `onclick` и `html`. Передавайте эти данные обработчику в ключе `params`.

{% endnote %}

## Возвращаемое значение

Метод возвращает текущий объект. Вызовы можно объединять в цепочку.

## Особенности

- Метод не проверяет описание. Ошибка в описании проявится только в браузере.
- Повторный вызов с тем же `type` добавит второй пункт, а не заменит первый. Если для этого типа просмотрщик сам подставляет текст, оба пункта получат данные последнего вызова. Для нескольких похожих действий задайте свои значения `type` и `text`.
- Действие `download` не попадает в меню. Без него кнопка скачивания ведет на адрес из `data-src`.

## Примеры

**Пример.** Код добавляет пункт удаления с обработчиком из расширения `demo.viewer.actions` и адрес для кнопки скачивания:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$attributes = ItemAttributes::buildAsUnknownType('/files/15/');
$attributes
    ->addAction([
        'type' => 'delete',
        'action' => 'BX.DemoApi.Viewer.remove',
        'params' => ['documentId' => 15],
        'extension' => 'demo.viewer.actions',
    ])
    ->addAction([
        'type' => 'download',
        'href' => '/files/15/?download=1',
    ])
;

echo implode(', ', array_column($attributes->getActions(), 'type'));
```

Код выведет `delete, download`. В меню будет один пункт — удаление. Кнопка скачивания получит адрес из второго действия.

## Смотрите также

- [ItemAttributes::getActions](get-actions.md)
- [ItemAttributes::clearActions](clear-actions.md)
- [Просмотр файлов ui.viewer](../../../../../ui/ui-viewer.md)
