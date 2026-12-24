# claude-code-tokencheck

Find out what your Claude Code usage is actually spent on. Reads your local logs only, no network calls, no API keys, Python 3 standard library.

**[Run it in the browser](https://alvovsky.ru/ru/tokencheck/?utm_source=github)** (page in Russian; your files are not uploaded) or use the scripts below.

![Cost of long sessions, long breaks and heavy start, before and after](leaks.png)

My logs, 14,605 turns before the changes and 17,296 after: context above 150k went from up to 20% of spend to 2%, breaks longer than the one-hour cache from 11% to 3%, heavy session start from 10% to 3%. These are upper bounds and they overlap. One user, no control group: measure your own.

## Use

```bash
python3 scripts/tokens_week.py   # week by week: session start, context, cost per turn
python3 scripts/xray.py          # last 30 days: cache misses after breaks, what fills the context
```

Unit: API-price equivalent, 1 = one input token. Anthropic does not publish how subscription limits are weighted, so this is not a percentage of your limit.

## Hooks

- `hooks/handoff.py`: once per session, at 100k of context, asks the model to write a short handoff file.
- `hooks/statusline.py`: context size and weekly limit usage in the status line.

Copy `handoff.py` to `~/.claude/hooks/`, `statusline.py` to `~/.claude/`, and merge into `~/.claude/settings.json`:

```json
{
  "hooks": {"UserPromptSubmit": [{"hooks": [{"type": "command", "command": "python3 ~/.claude/hooks/handoff.py"}]}]},
  "statusLine": {"type": "command", "command": "python3 ~/.claude/statusline.py"}
}
```

## По-русски

Скрипты показывают, на что уходят токены Claude Code: длинные сессии, паузы дольше часа, тяжёлый старт. Читают только локальные логи, в сеть не ходят. [Разбор в браузере](https://alvovsky.ru/ru/tokencheck/?utm_source=github).

A ready-made setup with a guide is sold separately: [TokenFixer](https://alvovsky.ru/tokenfixer/?utm_source=github). It is not in this repository.

MIT License
