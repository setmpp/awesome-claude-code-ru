# Awesome Claude Code на русском

> Курированный список ресурсов по [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) на русском.

Claude Code — официальный CLI/IDE-агент от Anthropic, выпущенный в 2024 и стремительно набирающий популярность в 2025-2026.

## Содержание

- [Что такое Claude Code](#что-такое-claude-code)
- [Установка](#установка)
- [Skills](#skills)
- [Sub-agents](#sub-agents)
- [Hooks](#hooks)
- [Slash commands](#slash-commands)
- [MCP-серверы для Claude Code](#mcp-серверы-для-claude-code)
- [Готовые конфиги](#готовые-конфиги)
- [Туториалы и статьи](#туториалы-и-статьи)
- [YouTube](#youtube)
- [Шаблоны CLAUDE.md](#шаблоны-claudemd)
- [Альтернативы](#альтернативы)

## Что такое Claude Code

Claude Code — это **autonomous coding agent**, который работает прямо в терминале и может:
- Читать, писать, редактировать файлы.
- Выполнять команды в shell.
- Использовать MCP-серверы как tools.
- Запускать суб-агентов для параллельных задач.
- Загружать **skills** — специализированные наборы инструкций под конкретные задачи.

## Установка

```bash
npm install -g @anthropic-ai/claude-code
claude  # запуск
```

Конфиг: `~/.config/claude/`.

## Skills

Skill — это папка с `SKILL.md`, описывающим узкую область знаний. Claude автоматически загружает skill, когда задача подходит под его описание.

- **[setmpp/claude-code-skills](https://github.com/setmpp/claude-code-skills)** — коллекция готовых SKILL.md (api-design, code-review, debugging-async, refactor-large-file, testing-pyramid, writing-docs).
- **[Linnex Contract Compare](https://github.com/zamb124/linnex-skills)** — сверяет пункт договора с решением из памяти проекта и приводит оба источника. Нужен доступ к Linnex MCP через OAuth.
- [Anthropic Skills документация](https://docs.claude.com/en/docs/agents-and-tools/agent-skills) — официальная спека.

## Sub-agents

Sub-agent — отдельный экземпляр Claude с собственным контекстом, который выполняет подзадачу и возвращает один итоговый ответ.

Полезно для:
- Read-only исследования кодовой базы (не засоряет основной контекст).
- Параллельных независимых задач.
- Архитектурного анализа.

## Hooks

Hooks выполняются автоматически на события (PostToolUse, Stop и др.). Применение:
- Авто-форматирование после редактирования файла.
- Запуск тестов перед `Stop`.
- Логирование действий агента.

## Slash commands

Кастомные команды в `~/.claude/commands/<name>.md`. Например `/explain-architecture`, `/security-review`.

## MCP-серверы для Claude Code

См. **[setmpp/awesome-mcp-servers-ru](https://github.com/setmpp/awesome-mcp-servers-ru)** — все MCP-серверы работают и в Claude Code, и в Claude Desktop.

Топ-must-have для Claude Code:
- `filesystem` — расширенная работа с ФС.
- `github` — issues, PR, search.
- `git` — git-операции с контекстом.
- `sequentialthinking` — поэтапное рассуждение.
- `memory` — knowledge graph между сессиями.

## Готовые конфиги

- **[setmpp/awesome-copilot-instructions](https://github.com/setmpp/awesome-copilot-instructions)** — `.instructions.md` для VS Code Copilot, многие применимы и к Claude.

## Туториалы и статьи

(добавь свой PR — раздел открыт)

## YouTube

(добавь свой PR)

## Шаблоны CLAUDE.md

`CLAUDE.md` — файл инструкций уровня репозитория. Загружается автоматически при работе агента в этом репо.

Хороший CLAUDE.md содержит:
- Стэк и версии.
- Команды build/test/lint.
- Конвенции проекта.
- Что НЕ трогать.
- Как запускать локально.

## Альтернативы

- [Cursor](https://cursor.com/) — AI-IDE с автокомплитом и agent mode.
- [GitHub Copilot Chat](https://docs.github.com/en/copilot) — в VS Code, JetBrains.
- [Cline](https://github.com/cline/cline) — open-source agent в VS Code.
- [Aider](https://aider.chat/) — CLI-агент, работает с любым LLM.
- [Continue](https://continue.dev/) — open-source аналог Copilot Chat.

## Контрибьютить

PR welcome. Формат:
```markdown
- **[Название](URL)** — короткое описание на русском.
```

## Лицензия

[MIT](LICENSE)
