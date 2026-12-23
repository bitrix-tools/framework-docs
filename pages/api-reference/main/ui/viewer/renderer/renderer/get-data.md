---
title: Получить данные для JS-класса Renderer::getData
description: Метод Renderer::getData возвращает данные файла, которые ядро отправляет JS-классу просмотрщика ui.viewer вместе с разметкой.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Renderer::getData` возвращает данные, по которым JS-класс показывает файл, например адрес и размеры окна. Переопределите метод, если JS-классу нужны данные от сервера.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\Renderer\Renderer`:

```php
public function getData()
```

## Возвращаемое значение

В базовом классе метод возвращает `null`. Наследник возвращает массив. Состав ключей зависит от JS-класса.

| Отрисовщик | Ключи массива |
| --- | --- |
| `Pdf`, `Code`, `Markdown` | `src` — адрес файла |
| `Audio` | `contentType` — MIME-тип, `src` — адрес файла |
| `Video` | `width` и `height` — размеры окна, `contentType` — MIME-тип, `src` — адрес файла, `sources` — список источников с ключами `src` и `type` |
| `Image`, `Stub`, `RestrictedBySize` | Метод возвращает `null` |

Если на сайте есть преобразованная копия видео, отрисовщик `Video` ставит ее первой в списке `sources`.

## Когда ядро вызывает метод {#calls}

Класс `Bitrix\Main\UI\Viewer\PreviewManager` вызывает метод сразу после [render](render.md) и добавляет результат в JSON-ответ. JS-класс читает данные из `response.data.data`.

## Особенности

- Ядро преобразует данные в JSON. При этом объект [Uri](../../../../web/uri/index.md) становится строкой, поэтому свойство `sourceUri` можно вернуть без преобразования.
- Браузер получает все содержимое массива. Не добавляйте в массив пути к файлам на сервере и другие служебные сведения.
- Если отрисовщик возвращает код встроенного типа, верните ключи, которые читает JS-класс этого типа. Для типа `document` нужен ключ `src`, для `video` — `width`, `height` и `sources`.

## Примеры

**Пример.** Отрисовщик `DemoDiagramRenderer` передает JS-классу адрес файла и масштаб. Код сам создает объект отрисовщика и выводит данные в том виде, в котором их получит браузер:

```php
<?php
use Bitrix\Main\UI\Viewer\Renderer\Renderer;
use Bitrix\Main\Web\Json;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoDiagramRenderer extends Renderer
{
    public function render()
    {
        return null;
    }

    public function getData()
    {
        return [
            'src' => $this->sourceUri,
            'scale' => $this->getOption('scale', 1),
        ];
    }
}

$renderer = new DemoDiagramRenderer('units.demodiagram', new Uri('/files/15/'));

echo Json::encode($renderer->getData());
```

Код выведет:

```text
{"src":"\/files\/15\/","scale":1}
```

## Смотрите также

- [Renderer::render](render.md)
- [Renderer::getOption](get-option.md)
