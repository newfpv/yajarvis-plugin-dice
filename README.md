# Монетка и кубик

**Официальный плагин [YaJarvis](https://github.com/newfpv/YaJarvis)** · Lua · v1.1.0

Подбросить монетку, бросить кубик, выбрать случайное число. И самый простой пример плагина для разработчиков.

[![release](https://img.shields.io/github/v/release/newfpv/yajarvis-plugin-dice?color=23232e&labelColor=14141b&style=flat-square)](https://github.com/newfpv/yajarvis-plugin-dice/releases/latest)
[![build](https://img.shields.io/github/actions/workflow/status/newfpv/yajarvis-plugin-dice/release.yml?label=build&color=23232e&labelColor=14141b&style=flat-square)](https://github.com/newfpv/yajarvis-plugin-dice/actions)
[![license](https://img.shields.io/badge/license-MIT-23232e?color=23232e&labelColor=14141b&style=flat-square)](LICENSE)

## Что умеет

- «Подбрось монетку», «брось кубик», «выбери число от 1 до 100».
- Работает без интернета.
- Ассистент сам бросает жребий, когда это нужно в разговоре.
- Короткий понятный код — пример, с которого удобно начать свой плагин.

## Примеры

| Скажите | Что будет |
|---|---|
| «Подбрось монетку» | Орёл |
| «Брось кубик» | Выпало 4 |
| «Выбери число от 1 до 100» | 37 |

## Установка

1. Откройте панель колонки с YaJarvis.
2. **Плагины → Каталог → Монетка и кубик → Установить.**

Колонка скачает архив из [последнего релиза](https://github.com/newfpv/yajarvis-plugin-dice/releases/latest), сверит `SHA256SUMS` и дальше будет обновлять плагин сама.

## Настройки

Настраивается на странице плагина в панели: «Плагины» → «Монетка и кубик». Там же вход в аккаунт, если он нужен.

## Доступ

- Права: `tools` — инструменты для ИИ, `commands` — быстрые фразы без ИИ.
- В интернет не ходит.

## Как устроен

```
plugin.json      манифест: id, версия, права, настройки
main.lua         код плагина (Lua 5.4)
.github/         сборка и релиз по тегу
```

## Разработка

```sh
luac -p main.lua   # проверить синтаксис (Lua 5.4)
```

**Выпуск версии.** Поднимите `version` в `plugin.json` и отправьте тег:

```sh
git tag v1.2.3 && git push origin v1.2.3
```

GitHub Actions соберёт архив и `SHA256SUMS` и опубликует релиз. Версию в каталоге обновите в
[`plugins/index.json`](https://github.com/newfpv/YaJarvis/blob/main/plugins/index.json) ядра.

Свой плагин можно начать с этого репозитория — как писать плагины, рассказано в [PLUGIN-AGENT.md](https://github.com/newfpv/YaJarvis/blob/main/docs/PLUGIN-AGENT.md).

## Лицензия

MIT
