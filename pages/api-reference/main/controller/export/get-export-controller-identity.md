---
title: Получить идентификатор контроллера Export::getExportControllerIdentity
description: Метод Export::getExportControllerIdentity возвращает идентификатор контроллера, к которому signExportParameters привязывает подпись параметров компонента.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Export::getExportControllerIdentity` возвращает идентификатор контроллера. К этому идентификатору метод [signExportParameters](sign-export-parameters.md) привязывает подпись.

Для выгрузки вызывать и переопределять метод не нужно. Метод `signExportParameters` получает идентификатор сам.

Сигнатура метода в классе `Bitrix\Main\Controller\Export`:

```php
public static function getExportControllerIdentity(): string
```

## Возвращаемое значение

Метод возвращает строку идентификатора контроллера.

## Смотрите также

- [Export::signExportParameters](sign-export-parameters.md)
- [Export — подписать параметры компонента](index.md#sign)
