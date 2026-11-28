# ai-coding-updates

[Русский](#русский) · [English](#english)

## Русский

Скилл для Claude и Codex. Он находит свежие обновления Claude, Claude Code, Codex и ChatGPT и объясняет, какие из них пригодятся именно вам и как их попробовать.

Журналы изменений этих инструментов длинные и написаны для инженеров. Скилл читает их за вас, отбирает до семи пунктов под вашу работу и к каждому даёт один конкретный шаг.

### Как пользоваться

Просто спросите:

- «Что нового в Claude Code за неделю?»
- «Какие новинки в Codex с 1 ноября?»
- «Что я пропустил в Claude?»

Каждая новинка в сводке выглядит так:

```
**1. <Что появилось, простыми словами>** · <Продукт и версия>, <дата>
Что это: ...
Чем полезно вам: ...
Доступность: подтверждена для вашей системы и тарифа / не подтверждена
Попробовать: один конкретный шаг
Источник: ссылка на официальную запись
```

В конце сводки стоит строка «Проверено до». Она показывает, какие продукты проверены полностью, а какие нет, и с какой даты начнётся следующая сводка.

### Что скилл обещает

- Берёт новинки только из официальных источников: журналы изменений и новости Anthropic и OpenAI, их репозитории на GitHub.
- Проверяет у каждой новинки дату, продукт и доступность. Если что-то подтвердить не удалось, пишет об этом прямо.
- Ничего не выдумывает. Если полезного за период нет, так и говорит.
- Только читает и сообщает. Сам ничего не устанавливает и не меняет в настройках.
- Не отправляет в поиск ваше имя, название проекта и другие личные данные.
- Если в приложении есть память, сохраняет в неё одну строку с датой последней проверки по каждому продукту и сообщает об этом в сводке. Эту строку можно удалить.

### Установка

**Claude Code** (терминал, вкладка Code в приложении, расширения для редакторов)

macOS и Linux:

```bash
git clone https://github.com/Shamil-Gabzalilov/ai-coding-updates ~/.claude/skills/ai-coding-updates
```

Windows (PowerShell):

```powershell
git clone https://github.com/Shamil-Gabzalilov/ai-coding-updates "$HOME\.claude\skills\ai-coding-updates"
```

Без git: скачайте `ai-coding-updates.zip` со страницы Releases и распакуйте так, чтобы получился файл `.claude/skills/ai-coding-updates/SKILL.md` в вашей домашней папке. Если скилл не появился, наберите `/reload-skills`.

**Приложения Claude** (claude.ai)

1. Скачайте `ai-coding-updates.zip` со страницы Releases. Кнопка «Download ZIP» на главной странице репозитория не подойдёт: в том архиве папка называется иначе.
2. Откройте Customize, затем Skills, нажмите «+», выберите Create skill и Upload a skill, загрузите архив.
3. В настройках (Settings, раздел Capabilities) должно быть включено выполнение кода и создание файлов.

Подробнее: [Use Skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

**Codex** (терминал, приложение, расширение для редактора)

```bash
git clone https://github.com/Shamil-Gabzalilov/ai-coding-updates ~/.agents/skills/ai-coding-updates
```

Чтобы вызвать скилл явно, наберите `$ai-coding-updates`. Если скилл не появился, перезапустите Codex. Подробнее: [документация Codex о скиллах](https://developers.openai.com/codex/skills).

**ChatGPT**

Откройте Plugins, вкладку Skills, нажмите Add и выберите Upload from your computer. По [справке OpenAI](https://help.openai.com/en/articles/20001066-skills-in-chatgpt), загрузка своих скиллов доступна на тарифах Business, Enterprise, Healthcare и Edu. В ChatGPT автор скилл не проверял.

### Сводка по расписанию

После первой сводки скилл один раз предложит присылать её регулярно, например раз в неделю, и покажет готовый запрос для расписания. Настроить расписание можно так:

- приложение Claude: раздел Scheduled во вкладке Code или в Cowork;
- Claude Code в терминале: команда `/schedule`;
- Codex: запланированные задачи (automations) в приложении;
- ChatGPT: раздел Scheduled.

Запуск по расписанию должен видеть скилл. Локальные задачи в том же приложении его видят. Облачные запуски часто видят только скиллы, которые лежат в проекте или включены в аккаунте, а не в домашней папке.

### Ограничения

- Нужен доступ в интернет. Без него скилл сообщит, что не может проверить источники, и остановится.
- Адреса официальных страниц со временем меняются. В скилле они проверены в ноябре 2026 года. Если страница переехала, скилл ищет её на официальном домене.
- Некоторые инструменты чтения страниц отдают пересказ вместо текста. Скилл это учитывает, но формулировки новинок стоит сверять по ссылке на источник.

### Автор и лицензия

Автор: Шамиль Габзалилов. Лицензия [MIT](LICENSE): пользуйтесь, меняйте и распространяйте свободно, сохраняя указание автора.

Замечания и предложения оставляйте в разделе Issues.

## English

A skill for Claude and Codex. It finds recent updates to Claude, Claude Code, Codex and ChatGPT and explains which ones matter for your work and how to try them.

The changelogs of these tools are long and written for engineers. The skill reads them for you, picks up to seven items that fit what you do, and gives one concrete step for each.

### How to use it

Just ask:

- "What's new in Claude Code this week?"
- "What changed in Codex since November 1?"
- "What did I miss in Claude?"

Each item in the digest looks like this:

```
**1. <What appeared, in plain words>** · <Product and version>, <date>
What it is: ...
Why it helps you: ...
Availability: confirmed for your platform and plan / not confirmed
Try it: one concrete step
Source: link to the official entry
```

The digest ends with a "Checked through" line. It shows which products were checked fully and which were not, and where the next digest will start.

### What the skill promises

- It takes updates only from official sources: the changelogs and news pages of Anthropic and OpenAI, and their GitHub repositories.
- It checks the date, product and availability of every item. If something could not be confirmed, it says so.
- It invents nothing. If the period has nothing useful, it tells you that.
- It only reads and reports. It does not install anything or change your settings.
- It keeps your name, project and other personal details out of search queries.
- If the app has a memory feature, it saves one line per product with the date of the last check and tells you so in the digest. You can delete that line.

### Installation

**Claude Code** (terminal, the Code tab in the desktop app, IDE extensions)

macOS and Linux:

```bash
git clone https://github.com/Shamil-Gabzalilov/ai-coding-updates ~/.claude/skills/ai-coding-updates
```

Windows (PowerShell):

```powershell
git clone https://github.com/Shamil-Gabzalilov/ai-coding-updates "$HOME\.claude\skills\ai-coding-updates"
```

Without git: download `ai-coding-updates.zip` from the Releases page and unpack it so that you get `.claude/skills/ai-coding-updates/SKILL.md` in your home folder. If the skill does not appear, type `/reload-skills`.

**Claude apps** (claude.ai)

1. Download `ai-coding-updates.zip` from the Releases page. The "Download ZIP" button on the repository page will not work: the folder inside that archive has a different name.
2. Open Customize, then Skills, click "+", choose Create skill and Upload a skill, and upload the archive.
3. Code execution and file creation must be turned on in Settings, under Capabilities.

More: [Use Skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

**Codex** (terminal, app, IDE extension)

```bash
git clone https://github.com/Shamil-Gabzalilov/ai-coding-updates ~/.agents/skills/ai-coding-updates
```

To call the skill explicitly, type `$ai-coding-updates`. If the skill does not appear, restart Codex. More: [Codex skills documentation](https://developers.openai.com/codex/skills).

**ChatGPT**

Open Plugins, go to the Skills tab, click Add and choose Upload from your computer. According to [OpenAI's help article](https://help.openai.com/en/articles/20001066-skills-in-chatgpt), uploading your own skills is available on Business, Enterprise, Healthcare and Edu plans. The author has not tested the skill in ChatGPT.

### Scheduled digest

After the first digest the skill offers, once, to send it regularly, for example every week, and shows a ready prompt for the schedule. Where to set it up:

- Claude desktop app: the Scheduled section in the Code tab or in Cowork;
- Claude Code in a terminal: the `/schedule` command;
- Codex: scheduled tasks (automations) in the app;
- ChatGPT: the Scheduled section.

The scheduled run has to see the skill. Local tasks in the same app do. Cloud runs often see only skills stored in the project or enabled on the account, not ones in your home folder.

### Limitations

- It needs web access. Without it the skill says it cannot check the sources and stops.
- Official page addresses move over time. The ones in the skill were checked in November 2026. If a page has moved, the skill looks for it on the official domain.
- Some page-reading tools return a summary instead of the text. The skill accounts for this, but it is worth checking the wording of an item against its source link.

### Author and license

Author: Shamil Gabzalilov. [MIT](LICENSE) license: use, change and share it freely, keeping the author notice.

Please leave feedback and suggestions in Issues.
