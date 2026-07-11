# Harness Engineering — агентні цикли

## Що це

Harness Engineering — підхід до AI-автоматизації, де замість одноразових промптів будується *програма-оболонка* (harness), що запускає агента у повторюваних циклах: спостереження → планування → дія → рефлексія.

Термін введений Борисом Черні (глава Claude Code, Anthropic) у 2026 р.

## Чому важливо

Одноразовий промпт — це запит. Harness — це продукт. Різниця:
- Агент може працювати годинами або днями без участі людини
- Цикл автоматично обробляє помилки, компактує контекст, продовжує роботу
- Масштабується: Черні керує тисячами агентів одночасно через harness

## Приклад

```bash
# Простий harness: запускати claude -p кожні 30 хвилин
# для обробки вхідних нотаток у Meweek

while true; do
  claude -p "Переглянь 00-Inbox/, розклади нотатки по розділах, оновлюй контекст" \
    --output-format json >> harness.log
  sleep 1800
done
```

Або через cron:
```
0 7 * * * claude -p "/daily-digest" >> ~/meweek/logs/digest.log
```

## Ключові компоненти harness

1. **Тригер** — cron, webhook, файлова подія
2. **Контекст** — передається агенту на кожному запуску (мінімальний, точний)
3. **Guardrails** — обмеження дій (які файли можна чіпати, які ні)
4. **Skills/tools** — набір можливостей агента всередині циклу
5. **Logging** — запис дій для аудиту та дебагу
6. **Exit condition** — умова завершення циклу

## Як використати в Meweek

| Рутина | Harness-підхід |
|---|---|
| AI Дайджест | `claude -p "/daily-digest"` за cron о 07:00 |
| Fitness звіти | `claude -p "fitness Микола підбий тиждень"` щонеділі |
| Weekly Review | `claude -p "/weekly-review"` кожного понеділка |
| Inbox processing | `claude -p` при появі нових файлів у `00-Inbox/` |

## Важливо після 15 червня 2026

`claude -p` (headless режим) переходить на Agent SDK Credit Pool. Обліковувати використання, щоб не перевищити ліміт кредитів ($20/міс для Pro).

## Оновлення (липень 2026): нативні Routines замінюють ручний cron-harness

Anthropic задокументував **Routines** — вбудовану фічу Claude Code, що формалізує саме цей ручний cron-підхід: збережена конфігурація (промпт + репозиторії + конектори) з тригером одного з трьох типів:

1. **Scheduled** — розклад (hourly/daily/weekday/weekly через веб-UI; довільний cron через `/schedule update` у CLI).
2. **API** — HTTP POST на per-routine ендпоінт з bearer-токеном.
3. **GitHub** — подія репозиторію (PR, push, issue, release тощо); вимагає окремо встановленого Claude GitHub App (`/web-setup` дає лише clone-права, не встановлює App).

Це саме той механізм, яким зараз виконується AI Дайджест Meweek — ручний приклад `while true + sleep` вище варто читати як пояснювальну модель, а не як рекомендовану реалізацію.

**Обмеження research preview**: погодинні ліміти на вебхуки (per-routine і per-account) — події понад ліміт **тихо відкидаються** без сповіщення. Якщо кількість активних рутин Meweek зростає (fitness, weekly-review, git-sync, daily-digest), варто періодично звіряти, що вони не конкурують за один ліміт.

## Джерела

- [Boris Cherny — Fortune, 11 червня 2026](https://fortune.com/2026/06/11/anthropic-claude-boris-cherny-doesnt-write-code-by-hand-anymore/)
- [Loop Engineering Guide (explainx.ai)](https://explainx.ai/blog/loop-engineering-coding-agents-claude-code-guide-2026)
- [Anthropic Engineer Loops Article](https://explainx.ai/blog/anthropic-engineer-loops-prompts-ai-coding-harness-engineering-2026)
- [Claude Code Docs — Routines](https://code.claude.com/docs/en/routines)
- [Introducing Routines in Claude Code](https://claude.com/blog/introducing-routines-in-claude-code)
- [[AI Дайджест 2026-07-11]]
