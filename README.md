# technical-writing-ru

Русскоязычная адаптация скилла `technical-writing` (из `cursor/plugins`, лицензия MIT) для работы в связке с русскими редакторскими скиллами (`humanizer-ru` и опционально `infostyle`).

## Что изменено относительно оригинала `cursor/plugins`

- Переведены правила Diátaxis, Google Developer Style, STE и однозначности формулировок.
- Удалены только сугубо англоязычные грамматические правила (артикли `the`/`a`, герундий `-ing`, serial commas).
- Делегирование `unslop` заменено на русскоязычный `humanizer-ru` (и опционально `infostyle`).

## Установка (Antigravity / Windows PowerShell)

### 1. Локально в папку проекта

Распакуйте папку `skills/technical-writing-ru` в `.agents/skills/technical-writing-ru` вашего проекта и поставьте рядом готовый русскоязычный редактор:

```powershell
# Рекомендуемый редактор ИИ-штампов и канцелярита с сохранением фактов:
npx skills add ilyautov/humanizer-ru -a antigravity --copy

# Опционально — инфостиль («Пиши, сокращай» / Главред):
npx skills add artgas1/infostyle-skill -a antigravity --copy
```

### 2. Через свой репозиторий на GitHub

Загрузите содержимое этого архива в корень нового репозитория (например, `<ваш-логин>/technical-writing-ru`), после чего скилл будет ставиться стандартной командой:

```powershell
npx skills add <ваш-логин>/technical-writing-ru --skill technical-writing-ru -a antigravity --copy
```
