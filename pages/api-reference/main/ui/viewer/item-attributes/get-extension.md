---
title: Получить имя JS-расширения ItemAttributes::getExtension
description: Метод ItemAttributes::getExtension возвращает имя JS-расширения из атрибута data-viewer-extension или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::getExtension` возвращает имя JS-расширения, которое просмотрщик загрузит перед показом файла. По этому имени код может подключить расширение заранее, чтобы пользователь не ждал загрузки при первом просмотре.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function getExtension()
```

## Возвращаемое значение

Метод возвращает строку или `null`, если расширение не задали. Метод не возвращает расширение имени файла, например `pdf`.

## Примеры

**Пример.** Код собирает расширения двух файлов, чтобы подключить их вместе с `ui.viewer`:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$files = [
    ItemAttributes::buildAsUnknownType('/files/15/')->setExtension('demo.viewer.scheme'),
    ItemAttributes::buildAsUnknownType('/files/16/'),
];

$extensions = ['ui.viewer'];
foreach ($files as $attributes)
{
    if ($attributes->getExtension() !== null)
    {
        $extensions[] = $attributes->getExtension();
    }
}

echo implode(', ', $extensions);
```

Код выведет `ui.viewer, demo.viewer.scheme`. Массив `$extensions` можно передать в метод [Extension::load](../../extension/load.md).

## Смотрите также

- [ItemAttributes::setExtension](set-extension.md)
- [Extension::load](../../extension/load.md)
