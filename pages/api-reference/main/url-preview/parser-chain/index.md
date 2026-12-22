---
title: ParserChain — цепочка парсеров метаданных
description: Класс Bitrix\Main\UrlPreview\ParserChain запускает парсеры метаданных для страницы и позволяет зарегистрировать свой парсер для хоста.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UrlPreview`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `ParserChain` заполняет метаданные ссылки: выбирает парсеры для страницы и запускает их по очереди, пока метаданные не соберутся полностью. Своих методов разбора у класса нет, работу выполняют парсеры-наследники `Bitrix\Main\UrlPreview\Parser`.

Обычно класс вызывают косвенно: [UrlPreview](../url-preview/index.md) создает [HtmlDocument](../html-document/index.md) и передает его в [extractMetadata](extract-metadata.md), когда загружает внешнюю страницу. Напрямую к классу приходят, когда нужен разбор своей разметки без сохранения в базу данных.

[registerMetadataParser](register-metadata-parser.md) — точка расширения: свой парсер для конкретного хоста. Так ядро разбирает страницы, которым общей цепочки мало, например страницы видеохостингов и соцсетей.

## Методы класса {#methods}

| Метод | Описание |
| --- | --- |
| [extractMetadata](extract-metadata.md) | Запускает парсеры метаданных для документа |
| [registerMetadataParser](register-metadata-parser.md) | Регистрирует свой парсер для хоста |

## Смотрите также

- [HtmlDocument](../html-document/index.md)
- [UrlPreview](../url-preview/index.md)
