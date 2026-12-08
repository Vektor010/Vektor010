<div align="center">

<img src="../assets/hud_banner_v2.svg" width="100%" alt="Vektor010 · NexCore PC Brand & AI Style"/>

# 🎨 Vektor010 · NexCore PC — Единый стандарт оформления GitHub и промптов для ИИ

### Общий дизайн-код, обязательное двуязычие (`RU` + `EN`), промпты для нейроИИ-артов и красивых `.gif`, теги и промо-футер для всех репозиториев

[![English](https://img.shields.io/badge/Language-English-00F0FF.svg?style=flat-square)](README.md)
[![Русский](https://img.shields.io/badge/Язык-Русский-8B5CF6.svg?style=flat-square)](README.ru.md)
[![Profile](https://img.shields.io/badge/GitHub-Vektor010-050814.svg?style=flat-square&logo=github&logoColor=00F0FF)](https://github.com/Vektor010)
[![Telegram](https://img.shields.io/badge/Telegram-@nexcorepc-050814.svg?style=flat-square&logo=telegram&logoColor=00F5FF)](https://t.me/nexcorepc/)

</div>

---

<a id="toc"></a>
## 📑 Содержание

- [🤖 Главный Prompt для новых ИИ-ассистентов](#ai-master-prompt)
- [🌐 Обязательное правило 2 языков (`RU` + `EN`)](#bilingual-rule)
- [🎨 Фирменная палитра (Dark Cyber-Obsidian / NexCore HUD)](#color-dna)
- [🖼️ Промты для нейроИИ: арты `16:9`, красивые `.gif` и `ffmpeg`](#visual-prompts)
- [⚡ Промт для 60fps SVG-схем и разделителей](#svg-prompts)
- [🧱 9-блочный каркас `README`](#readme-layout)
- [🏷️ Теги репозитория (`GitHub Topics`)](#github-tags)
- [📣 Готовый промо-блок групп и соцсетей в конец README](#social-footer)

---

<a id="ai-master-prompt"></a>
## 🤖 1. Готовый Master Prompt для новых ИИ и контрибьюторов

> Вставьте этот текст в `AGENTS.md` / `GEMINI.md` / `CLAUDE.md` нового репозитория или в первое сообщение новому ИИ — и любая нейросеть сразу поймёт наш стиль **Vektor010 / NexCore PC**:

```markdown
Ты оформляешь и развиваешь GitHub-репозиторий автора Vektor010 (экосистема NexCore PC).
Публичный эталон стиля: https://github.com/Vektor010/Vektor010/tree/master/style

Строго соблюдай единый стандарт:

1. ОБЯЗАТЕЛЬНО 2 ЯЗЫКА (RU + EN):
   - В каждом репозитории документация и главный README ведутся в двух равноправных версиях: `README.md` (English) и `README.ru.md` (Русский, или `README_EN.md` по схеме профиля).
   - Под заголовком в обоих файлах обязательно ставь переключатель языка:
     `[![English](https://img.shields.io/badge/Language-English-00F0FF.svg?style=flat-square)](README.md) [![Русский](https://img.shields.io/badge/Язык-Русский-8B5CF6.svg?style=flat-square)](README.ru.md)`
   - Разделы, таблицы, иллюстрации и ссылки синхронизированы 1-в-1. Текст естественный, без машинной кальки.

2. ПОДАЧА И ТОЧНОСТЬ (ZERO-FABRICATION):
   - Пиши так, чтобы новичок прошёл инструкцию с первого раза, сохраняя точность уровня Senior-инженера.
   - Запрещено выдумывать команды, пути, флаги, замеры и ссылки.
   - Блоки кода — One-Click Copy Safe (без `$ `, `# ` и пояснений внутри блока).

3. ВИЗУАЛЬНАЯ ДНК (DARK CYBER-OBSIDIAN / NEXCORE HUD):
   - Палитра под GitHub Dark Mode: фон `#050510` / `#03050C` / `#0d1117`, электрик-циан `#00F0FF` / `#00FFFF`, неон-фиолетовый `#8B5CF6` / `#FF00FF`, изумруд `#10B981`, янтарь `#F59E0B`.
   - Шапка `<div align="center">`: 16:9 нейро-арт или плавный бесшовный `.gif` (строго БЕЗ текста и логотипов внутри растра), заголовок, цепляющий 1-строчный слоган, бейджи `shields.io` (`flat-square`), переключатель `RU/EN` и 60fps SVG-разделитель.
   - В пользовательских гайдах вместо текстового ` ```mermaid ` используй автономные 60fps SVG-схемы.

4. ТЕГИ И ПРОМО В КОНЦЕ:
   - После создания или обновления репо обязательно предложи 8–15 точных GitHub Topics (`kebab-case`) для блока *About -> Topics*.
   - В самом конце каждого `README.md` и `README.ru.md` размещай центрированный промо-блок групп и соцсетей `NexCore PC / Vektor010` (`Telegram @nexcorepc` -> `https://t.me/nexcorepc/`, `YouTube @Skylake159`, `Steam 159rus`, `GitHub Vektor010`).
   - На каждом бейдже соцсети пиши строго ОДНО короткое имя/хэндл (например `@nexcorepc` — ЗАПРЕЩЕНО дублировать `NexCore PC | @nexcorepc` в одном бейдже).
```

---

<a id="bilingual-rule"></a>
## 🌐 2. Обязательное правило 2 языков (`RU` + `EN`)

| Правило | Стандарт | Зачем |
| :--- | :--- | :--- |
| **Основные файлы** | `README.md` (English) + `README.ru.md` (Русский) | Английский даёт глобальный поиск GitHub и звёзды; русский — удобство нашему комьюнити |
| **Переключатель сверху** | Сразу под названием и бейджами в **обоих** файлах | Читатель меняет язык в 1 клик без прокрутки |
| **Зеркальность 1-в-1** | Одинаковые разделы, таблицы, команды и пути к артам | Нет расхождений между версиями |
| **Доп. разделы** | `docs/en/...` + `docs/ru/...` или пары `*.md` / `*.ru.md` | Порядок даже в крупных многостраничных базах знаний |

---

<a id="color-dna"></a>
## 🎨 3. Фирменная палитра (Dark Cyber-Obsidian / NexCore HUD)

| Цвет | Hex | Где используется |
| :--- | :--- | :--- |
| **Obsidian Void** | `#050510` / `#03050C` / `#0d1117` | Фон баннеров, GIF и SVG — бесшовно сливается с GitHub Dark Mode |
| **Dark Glass Node** | `#080B1A` / `#141B34` | Полупрозрачные карточки узлов и блоков в SVG |
| **Electric Cyan** | `#00F0FF` / `#00FFFF` / `#00F5FF` | Главный акцент, оптоволокно, потоки данных, основные кнопки |
| **Neon Violet / Magenta** | `#8B5CF6` / `#BD00FF` / `#FF00FF` | Архитектура, ИИ-ядро, щиты, туннели и вторые акценты |
| **Emerald Green** | `#10B981` / `#6EE7B7` | Скорость, стабильность, аппаратное ускорение, прямые пути |
| **Amber Gold** | `#F59E0B` / `#FCD34D` | Важные предупреждения, тонкая настройка, критические пороги |

---

<a id="visual-prompts"></a>
## 🖼️ 4. Промты для нейроИИ: арты `16:9` и красивые плавные `.gif`

### А. Статичный Hero-баннер (`16:9` — Flux, Midjourney, Gemini / Imagen, Ideogram)

Замените `[PROJECT_SUBJECT]` на визуальную метафору конкретного репозитория (пример: матовый чип, стеклянный щит, серверная призма, роутер с голограммой, звуковой ЦАП):

```text
Ultra-clean 3D cyberpunk hardware & tech product photography, Unreal Engine 5 Octane render, 16:9 wide GitHub banner composition.
Background: seamless deep pitch-black obsidian studio void (#03050C to #050510) blending naturally into darkness, subtle dark smoked-glass floor, fine cyber micro-grid lines, and soft low-lying volumetric mist.
Subject: [PROJECT_SUBJECT — e.g. a sleek dark translucent obsidian glass cube core hovering above a matte-black brushed metal pedestal, emitting crisp electric-cyan (#00F0FF) and neon-violet (#8B5CF6) optical fiber traces and glowing torus portal rings].
Lighting & Palette: strictly deep obsidian black (#050510), electric cyan (#00F0FF), neon violet (#8B5CF6 / #BD00FF), and subtle emerald accents (#10B981). High contrast, razor-sharp reflections, cinematic rim lighting, balanced center-weighted composition for a dark GitHub README header.
Strict negative rules: ZERO text, NO letters, NO words, NO numbers, NO watermarks, NO UI screenshots, NO messy clutter, NO bright white background, NO human faces.
```

### Б. Красивый зацикленный GIF — Вариант 1: Image-to-Video (ЛУЧШЕЕ КАЧЕСТВО)

Сначала генерируем картинку промптом **А**, затем отдаём её в **Veo / Kling / Runway / Luma Dream Machine**:

```text
Seamless 5-second infinite loop animation, locked tripod static camera (ZERO camera shake, ZERO zoom jumps, ZERO pan drift, ZERO object morphing).
Keep the pitch-black obsidian background (#03050C to #050510) and solid hardware/glass geometry razor-sharp and completely still.
Only animate silky-smooth 60fps glowing energy: electric-cyan (#00F0FF) and neon-violet (#8B5CF6) data packets gliding continuously along the optical fiber lines and internal circuit traces, subtle breathing rim glow on the glass core, delicate floating micro-particles in the dark void, and slow gentle drift of low mist.
End frame matches start frame seamlessly for an invisible infinite loop.
Strict negative rules: ZERO text, NO distorted shapes, NO flickering frames, NO color shifts to bright backgrounds.
```

### В. Красивый зацикленный GIF — Вариант 2: Text-to-Video (генерация сразу с нуля)

```text
Seamless 4-second looping abstract dark cyberpunk hardware animation, locked static centered camera, 16:9 widescreen composition.
Deep pitch-black obsidian studio void (#03050C) with a subtle dark smoked-glass grid horizon. In the center, a sleek futuristic dark-glass prism core pulses softly while smooth streams of electric-cyan (#00F0FF), neon-violet (#8B5CF6), and emerald (#10B981) light particles flow continuously in an endless rhythmic loop.
Ultra-clean Octane 3D render look, high contrast, fluid motion, zero text, zero logos, zero watermarks, zero camera movement.
```

### Г. Сборка чистого `.gif` для GitHub без артефактов (`ffmpeg`)

Двухпроходная палитра убирает «квадраты» на тёмном обсидиане `#050510` и держит вес около **1.5–2.5 МБ**:

```powershell
ffmpeg -i input.mp4 -vf "fps=20,scale=900:-1:flags=lanczos,split[s0][s1];[s0]palettegen=max_colors=192:stats_mode=diff[p];[s1][p]paletteuse=dither=bayer:bayer_scale=3" -loop 0 assets/illustrations/hero.gif
```

---

<a id="svg-prompts"></a>
## ⚡ 5. Промт для живых 60fps векторных SVG-схем

```text
Создай автономный валидный SVG-файл (без внешних шрифтов и JS-скриптов) в стиле Vektor010 Dark Cyber-Obsidian:
- `viewBox="0 0 1200 340"`, `width="100%"`, `height="100%"`.
- Фон: тёмный обсидиан (`#050510` -> `#03050C`), поверх тонкая сетка `32x32` (`#1a1a3a`), внешняя неоновая рамка (`#4C1D95` / `#00ffff` / `#8B5CF6`).
- Карточки узлов: тёмное стекло (`#080B1A` -> `#141B34`), скругление `rx="12"`, цветные обводки `#00F0FF`, `#8B5CF6`, `#10B981`, `#F59E0B`.
- Анимация 60fps: бегущие пунктирные лучи через CSS `@keyframes` (`stroke-dashoffset`) + светящиеся частицы `<circle>` через `<animateMotion>` + мягкое неоновое свечение `<filter>` (`feGaussianBlur stdDeviation="4"`).
- Текст: контрастный `#F8FAFC` / `#CBD5E1`, шрифты `system-ui, sans-serif` и `ui-monospace, Consolas, monospace`, без наложения строк.
- Тема схемы: [ОПИШИТЕ_АРХИТЕКТУРУ_ИЛИ_ПОТОК_ДАННЫХ].
```

---

<a id="readme-layout"></a>
## 🧱 6. 9-блочный каркас любого `README`

1. **Hero-шапка (`<div align="center">`)**: `.gif` или `.jpg` `16:9` + `# Название` + 1-строчный подзаголовок + `shields.io` (`flat-square`) бейджи + переключатель `RU | EN` + SVG-разделитель.
2. **Содержание (`<a id="toc"></a>`)**: быстрые якоря по разделам.
3. **Зачем это нужно (боль → решение)**: 3–5 ключевых преимуществ.
4. **Быстрый старт**: минимум шагов + команды с копированием в 1 клик.
5. **Таблица задач / навигации**: `Задача | Куда перейти | Что получите`.
6. **Как работает под капотом**: `60fps` SVG-схема + понятное объяснение.
7. **Ошибки и откат**: диагностика проблем и безопасный возврат назад.
8. **GitHub-теги (Topics)**: список из `8–15` тегов для *About → Topics*.
9. **Финальный промо-блок групп и соцсетей**: ссылки на `NexCore PC` / `Vektor010`.

---

<a id="github-tags"></a>
## 🏷️ 7. Правила подбора тегов (`GitHub Topics`)

В каждый репозиторий ставим **8–15 тегов** в нижнем регистре (`kebab-case`) в правый блок *About → Topics*:

* **2–3 тега — суть/задача** (`kernel-tweaks`, `selective-routing`, `debloat`, `fps-boost`)
* **2–3 тега — стек/технология** (`csharp`, `wpf`, `powershell`, `python`, `nftables`, `linux`)
* **2–3 тега — платформа** (`windows-11`, `openwrt`, `android`, `cs2`, `audio`)
* **2–3 тега — формат/категория** (`optimization`, `low-latency`, `open-source`, `documentation`, `bilingual`)

---

<a id="social-footer"></a>
## 📣 8. Финальный промо-блок групп и соцсетей (копировать в конец каждого README)

```markdown
---

<div align="center">

### 🌐 Наши группы, новости и соцсети · NexCore PC / Vektor010

> Подписывайтесь, чтобы не пропускать новые утилиты, гайды, конфиги и обновления:

[![Telegram](https://img.shields.io/badge/Telegram-%40nexcorepc-050814?style=for-the-badge&logo=telegram&logoColor=00F5FF)](https://t.me/nexcorepc/)
[![YouTube](https://img.shields.io/badge/YouTube-%40Skylake159-050814?style=for-the-badge&logo=youtube&logoColor=FF00E5)](https://www.youtube.com/@Skylake159/videos)
[![Steam](https://img.shields.io/badge/Steam-159rus-050814?style=for-the-badge&logo=steam&logoColor=BD00FF)](https://steamcommunity.com/id/159rus/)
[![GitHub](https://img.shields.io/badge/GitHub-Vektor010-050814?style=for-the-badge&logo=github&logoColor=00F0FF)](https://github.com/Vektor010)

<br>

<sub>Если репозиторий оказался полезен — поставьте ⭐ Star и присоединяйтесь к нашему Telegram-сообществу!</sub>

</div>
```
