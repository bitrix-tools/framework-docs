---
title: Получить атрибуты строкой для HTML-тега ItemAttributes::toString
description: Метод ItemAttributes::toString возвращает атрибуты просмотрщика строкой, которую подставляют в HTML-тег.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::toString` собирает атрибуты, источники видео и действия в строку для HTML-тега. Такую же строку вернет сам объект, если вывести его через `echo` или подставить в шаблон.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function toString()
```

## Возвращаемое значение

Метод возвращает строку вида `имя="значение" имя="значение" `. Источники попадают в атрибут `data-sources`, действия — в `data-actions`. Если источников или действий нет, метод не добавляет эти атрибуты.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ArgumentException` | Список действий или источников нельзя преобразовать в JSON, например в нем есть значение `NAN` |

## Особенности

- Метод экранирует значения всех атрибутов функцией `htmlspecialcharsbx`. Не экранируйте адрес, заголовок и свои атрибуты заранее.
- Класс дважды экранирует значения, которые задали методами [setTitle](set-title.md), [setGroupBy](set-group-by.md) и [setTypeClass](set-type-class.md). Первый раз значение экранирует сеттер, второй — `toString`. Как это влияет на заголовок — на странице [setTitle](set-title.md).
- Метод не экранирует имена атрибутов. Не берите их из данных пользователя.
- Для значений `null` и `false` метод выводит атрибут с пустым значением, а не пропускает его. Чтобы удалить атрибут, вызовите [unsetAttribute](unset-attribute.md).

## Примеры

**Пример.** Код добавляет действие с кавычкой и угловыми скобками в тексте и выводит строку атрибутов:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$attributes = ItemAttributes::buildAsUnknownType('/local/show-file.php?fileId=15&mode=view');
$attributes->addAction([
    'type' => 'info',
    'text' => "File's <info>",
]);

echo $attributes->toString();
```

Код выведет:

```html
data-viewer="" data-viewer-type="unknown" data-src="/local/show-file.php?fileId=15&amp;mode=view" data-actions='[{&quot;type&quot;:&quot;info&quot;,&quot;text&quot;:&quot;File\u0027s \u003Cinfo\u003E&quot;}]'
```

Подставьте объект в тег, например `<a href="#" <?= $attributes ?>>`.

## Смотрите также

- [ItemAttributes::toDataSet](to-data-set.md)
- [ItemAttributes::toVueBind](to-vue-bind.md)
- [Json::encode](../../../web/json/encode.md)
- [Просмотр файлов ui.viewer](../../../../../ui/ui-viewer.md)
