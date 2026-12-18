---
title: Получить стили строкой EventMessageThemeCompiler::getStylesString
description: Метод EventMessageThemeCompiler::getStylesString собирает стили письма в блок style. Файлы читаются в порядке сортировки, отсутствующие файлы пропускаются.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageThemeCompiler::getStylesString` собирает содержимое файлов стилей в строку с блоком `style`. Строку подставляет [execute](execute.md) вместо метки [showStyles](show-styles.md).

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageThemeCompiler`:

```php
public function getStylesString()
```

## Возвращаемое значение

Метод возвращает строку с блоком `<style type="text/css">`. Внутрь блока входят стили темы из шаблона сайта и содержимое файлов из списка стилей.

Если стилей нет, метод возвращает пустую строку и блок `style` не добавляет.

## Особенности

Файлы читаются в порядке значения сортировки. Перед содержимым каждого файла в строку добавляется комментарий с его путем.

Отсутствующий файл пропускается без ошибки. Путь файла складывается из корня сайта и значения из [setStyle](set-style.md).

Стили читаются в момент подстановки, а не в момент добавления файла. Поэтому файл, добавленный в шаблоне позже, все равно попадает в письмо.

## Примеры

**Пример.** Код создает временный файл стилей, собирает строку стилей и удаляет файл:

```php
<?php
use Bitrix\Main\Mail\EventMessageThemeCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$stylePath = '/local/demo_theme_style.css';
$styleFile = $_SERVER['DOCUMENT_ROOT'] . $stylePath;

file_put_contents($styleFile, '.demo-theme { color: #333333; }');

$compiler = new EventMessageThemeCompiler(null, '<p>Тело письма</p>', true);
$compiler->setStyle($stylePath);

try
{
    echo $compiler->getStylesString() . PHP_EOL;
}
finally
{
    unlink($styleFile);
}
```

Код выведет:

```text
<style type="text/css">
/* /local/demo_theme_style.css */
.demo-theme { color: #333333; }

</style>
```

## Смотрите также

- [EventMessageThemeCompiler::showStyles](show-styles.md)
- [EventMessageThemeCompiler::getStyles](get-styles.md)
