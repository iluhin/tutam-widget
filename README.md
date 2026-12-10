# Tutam widget: a free city chat for any website

![Tutam: city chats of Russia](cover.jpg)

> Далеко только на карте. Выбери город и начни разговор.

[Tutam](https://gdesvoi.ru) is a free online chat of your city: people in 170+ Russian cities talk with those who live nearby, without registration.
The widget puts that city chat on any website with one line of code.

**Builder with live preview and ready code: [gdesvoi.ru/chat-dlya-sayta](https://gdesvoi.ru/chat-dlya-sayta)** (no account needed).

## Install

Paste before `</body>`, or into an HTML block of Tilda, WordPress, Bitrix or any site builder:

```html
<script src="https://gdesvoi.ru/widget.js" data-city="Казань" async></script>
```

Every `data-*` attribute is optional. Without `data-city` the visitor picks the city.

## What it is and what it is not

- It is a **community chat**: your visitors talk with residents of their city and with each other.
- It is **not** an operator support chat. To answer customers on behalf of a company, use a live-chat or help-desk service.

## Options

Chat:

| Attribute | Values | Default |
|---|---|---|
| `city` | a city from the chat list | visitor picks |
| `lock` | `1` = the city cannot be changed | `0` |
| `scheme` | `city`, `aurora`, `sunset`, `matcha`, `caramel`, `lavender`, `graphite`, `play`, `weather` | `city` |
| `theme` | `light`, `dark`, `auto` | `light` |
| `accent` | `#rrggbb` | scheme color |
| `radius` | 0-28 | 20 |
| `font` | `system`, `inter`, `roboto`, `montserrat`, `nunito`, `manrope`, `golos`, `ptsans` | `system` |
| `title` | up to 40 characters | city chat name |
| `greet` | up to 160 characters, greeting at the top of the feed | none |
| `guest` | `0` = no guest sign-in button | `1` |
| `online` | `0` = hide the online counter | `1` |
| `sound` | `0` = no sound for private messages | `1` |

Window and button:

| Attribute | Values | Default |
|---|---|---|
| `mode` | `bubble` (corner button) or `inline` (block on the page) | `bubble` |
| `target` | CSS selector of the block for `inline` | before the script tag |
| `position` | `right`, `left` | `right` |
| `offset-x`, `offset-y` | 0-200 | 20 |
| `size` | 44-80, button diameter | 60 |
| `button` | `#rrggbb`, button color | accent or scheme color |
| `icon` | `chat`, `logo`, `heart`, `wave` | `chat` |
| `label` | button text, up to 30 characters | none |
| `badge` | `0` = no unread counter | `1` |
| `width` | 300-520 | 380 |
| `height` | 380-820 | 600 |

## Examples

Corner button with the Moscow chat and a dark theme:

```html
<script src="https://gdesvoi.ru/widget.js" data-city="Москва" data-theme="dark" async></script>
```

The chat as a block inside the page, Saint Petersburg only:

```html
<div id="city-chat"></div>
<script src="https://gdesvoi.ru/widget.js" data-mode="inline" data-target="#city-chat"
  data-city="Санкт-Петербург" data-lock="1" async></script>
```

## How it works

- The loader draws the button and the window in a closed Shadow DOM, so the host page styles do not break it.
- The chat runs in an iframe from gdesvoi.ru; the host page cannot read it.
- It works without third-party cookies (Safari, incognito).
- The small "Tutam" credit inside the widget stays visible and cannot be turned off.

## Links

- Chat of your city: [gdesvoi.ru](https://gdesvoi.ru)
- Moscow chat: [gdesvoi.ru/moskva](https://gdesvoi.ru/moskva)
- Saint Petersburg chat: [gdesvoi.ru/sankt-peterburg](https://gdesvoi.ru/sankt-peterburg)
- Widget builder: [gdesvoi.ru/chat-dlya-sayta](https://gdesvoi.ru/chat-dlya-sayta)

This repository holds documentation only; the widget is served from gdesvoi.ru.
