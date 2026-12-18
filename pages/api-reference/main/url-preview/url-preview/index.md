---
title: UrlPreview — предпросмотр ссылок
description: Класс Bitrix\Main\UrlPreview\UrlPreview получает метаданные внешних страниц и строит предпросмотр внутренних страниц сайта.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UrlPreview`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `UrlPreview` строит предпросмотр ссылки: заголовок, описание, картинку и код встраиваемой рамки. Для внешней страницы он читает ее разметку, для внутренней страницы сайта вызывает обработчик из [Router](../router/index.md).

Метаданные хранятся в [UrlMetadataTable](../url-metadata-table/index.md). Запись типа `TYPE_STATIC` описывает внешнюю страницу, `TYPE_DYNAMIC` описывает внутреннюю страницу, `TYPE_TEMPORARY` резервирует место до загрузки, `TYPE_FILE` описывает файл по ссылке.

Класс работает в паре с полем типа `url_preview` и с сообщениями. Описание типа поля есть в статье [Пользовательские поля](../../../../cms-basics/userfields.md).

Предпросмотр включается опцией `url_preview_enable` модуля `main`. Пока опция выключена, [isEnabled](is-enabled.md) возвращает `false`, а методы, которые читают и сохраняют метаданные, сразу возвращают `false` или `null`.

## Порядок работы

1. Получить метаданные адреса методом [getMetadataByUrl](get-metadata-by-url.md). Метод ищет запись в базе данных и при необходимости загружает метаданные внешней страницы.
2. Для внутренней страницы добавить HTML методом [getMetadataAndHtmlByUrl](get-metadata-and-html-by-url.md) или [getDynamicPreview](get-dynamic-preview.md).
3. Вывести готовый блок методом [showView](show-view.md) или собрать разметку из полей записи.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getMetadataByUrl](get-metadata-by-url.md) | Возвращает метаданные адреса, при необходимости загружает и сохраняет их | |
| [showView](show-view.md) | Выводит HTML-код предпросмотра для пользовательского поля | |
| [showEdit](show-edit.md) | Выводит HTML-код формы правки предпросмотра | |
| [isUrlCached](is-url-cached.md) | Проверяет, есть ли метаданные адреса в базе данных | |
| [getMetadataAndHtmlByUrl](get-metadata-and-html-by-url.md) | Возвращает метаданные адреса и HTML для внутренней страницы | |
| [getMetadataAndHtmlByIds](get-metadata-and-html-by-ids.md) | Возвращает метаданные и HTML для списка идентификаторов | |
| [getMetadataByIds](get-metadata-by-ids.md) | Возвращает метаданные для списка идентификаторов | |
| [reserveIdForUrl](reserve-id-for-url.md) | Создает временную запись для адреса или возвращает идентификатор существующей | |
| [resolveTemporaryMetadata](resolve-temporary-metadata.md) | Заполняет временную запись метаданными адреса | |
| [getDynamicPreview](get-dynamic-preview.md) | Строит HTML-код предпросмотра внутренней страницы | |
| [getImAttach](get-im-attach.md) | Возвращает вложение для сообщения по внутренней ссылке | |
| [getImRich](get-im-rich.md) | Возвращает данные богатой ссылки для сообщения | |
| [checkDynamicPreviewAccess](check-dynamic-preview-access.md) | Проверяет доступ пользователя к внутренней странице | |
| [setMetadataImage](set-metadata-image.md) | Задает картинку записи метаданных | |
| [isEnabled](is-enabled.md) | Проверяет, включен ли предпросмотр в настройках модуля | |
| [sign](sign.md) | Подписывает значение солью предпросмотра | |
| [getCurrentUserId](get-current-user-id.md) | Возвращает идентификатор текущего пользователя | |
| [isHostTrusted](is-host-trusted.md) | Проверяет, входит ли хост в список доверенных | |
| [fetchVideoMetaData](fetch-video-metadata.md) | Загружает метаданные видео и собирает рамку | |
| [getInnerFrameUrl](get-inner-frame-url.md) | Возвращает адрес внутренней рамки для проигрывателя | |

Проверка приватности IP-адреса есть в устаревшем методе `isIpAddressPrivate`. Метод помечен `@deprecated` и передает работу классу `Bitrix\Main\Web\IpAddress`. Используйте метод `isPrivate` этого класса.

## Константы

| Константа | Значение | Описание |
| --- | --- | --- |
| `SIGN_SALT` | `url_preview` | Соль, которой [sign](sign.md) подписывает значения |
| `USER_AGENT` | Строка браузера Chrome 118 с пометкой `(Bitrix link preview)` | Заголовок User-Agent для запросов за метаданными |
| `MAX_DESCRIPTION` | `500` | Предельная длина описания в символах |
| `MAX_FILE_SIZE` | `1048576` | Предельный размер загружаемого файла в байтах |
| `FILE_RANGE` | `1023` | Сколько байт картинки читают, чтобы узнать ее размеры |
| `IFRAME_MAX_WIDTH` | `640` | Ширина рамки видео по умолчанию |
| `IFRAME_MAX_HEIGHT` | `340` | Высота рамки видео по умолчанию |

## Смотрите также

- [UrlMetadataTable](../url-metadata-table/index.md)
- [Router](../router/index.md)
- [Пользовательские поля](../../../../cms-basics/userfields.md)
