---
title: HtmlDocument — разбор HTML страницы для предпросмотра
description: Класс Bitrix\Main\UrlPreview\HtmlDocument хранит HTML-код страницы и метаданные ссылки, которые из него извлекают парсеры.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UrlPreview`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `HtmlDocument` описывает одну разобранную страницу: ее адрес, HTML-код и метаданные ссылки — заголовок, описание, картинку, код встраивания, срок жизни и дополнительные поля. Парсеры метаданных заполняют документ, а вызывающий код читает готовые значения.

Своими методами класс документ не создает: его собирает [UrlPreview](../url-preview/index.md), когда загружает внешнюю страницу, и передает в [ParserChain::extractMetadata](../parser-chain/extract-metadata.md). Парсер наследует `Bitrix\Main\UrlPreview\Parser`, получает документ в метод `handle` и вызывает сеттеры этого класса.

Сеттеры документа проверяют значения перед записью: очищают текст, проверяют доступность картинки, отбрасывают код встраивания для недоверенных хостов. Геттеры возвращают то, что записал предыдущий парсер, или `null`, если поле не заполнено.

## Методы класса {#methods}

| Метод | Описание |
| --- | --- |
| [__construct](construct.md) | Создает документ из HTML-кода и адреса страницы |
| [getUri](get-uri.md) | Возвращает адрес страницы |
| [getHtml](get-html.md) | Возвращает HTML-код страницы |
| [checkMetadata](check-metadata.md) | Проверяет, что обязательные метаданные заполнены |
| [getMetadata](get-metadata.md) | Возвращает все метаданные документа |
| [getTitle](get-title.md) | Возвращает заголовок страницы |
| [setTitle](set-title.md) | Задает заголовок страницы |
| [getDescription](get-description.md) | Возвращает описание страницы |
| [setDescription](set-description.md) | Задает описание страницы |
| [getImage](get-image.md) | Возвращает адрес главной картинки |
| [setImage](set-image.md) | Задает главную картинку страницы |
| [getEmdbed](get-emdbed.md) | Возвращает код встраивания страницы |
| [setEmbed](set-embed.md) | Задает код встраивания для доверенного хоста |
| [setExtraField](set-extra-field.md) | Записывает дополнительное поле метаданных |
| [getExtraField](get-extra-field.md) | Возвращает дополнительное поле метаданных |
| [setDateExpire](set-date-expire.md) | Задает срок жизни метаданных |
| [getDateExpire](get-date-expire.md) | Возвращает срок жизни метаданных |
| [setEncoding](set-encoding.md) | Задает кодировку страницы |
| [getEncoding](get-encoding.md) | Возвращает кодировку страницы |
| [detectEncoding](detect-encoding.md) | Определяет кодировку по разметке страницы |
| [extractElementAttributes](extract-element-attributes.md) | Возвращает атрибуты тегов указанного вида |
| [getMetaContent](get-meta-content.md) | Возвращает значение тега `meta` |
| [getLinkHref](get-link-href.md) | Возвращает адрес из тега `link` |

## Константы {#constants}

| Константа | Значение | Описание |
| --- | --- | --- |
| `MAX_IMAGES` | `4` | Сколько адресов картинок сохраняет поле `IMAGES` |
| `MAX_IMAGE_URL_LENGTH` | `2000` | Предельная длина адреса картинки в символах. Более длинный адрес отбрасывается |
| `MAX_HTML_LENGTH` | `1048576` | Предельная длина HTML-кода в байтах. Остаток отбрасывается в конструкторе |

## Смотрите также

- [UrlMetadataTable](../url-metadata-table/index.md)
- [UrlPreview](../url-preview/index.md)
- [ParserChain](../parser-chain/index.md)
