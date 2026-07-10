# Claude Code — Managed Settings

## Що це

Managed Settings — механізм централізованого керування налаштуваннями Claude Code для команд і організацій. Адміністратор задає обмеження, які користувачі або проєктні файли не можуть перевизначити.

Введено у версії 2.1.175 (12 червня 2026).

## Ключові параметри

### `enforceAvailableModels`
Коли увімкнено:
- Список `availableModels` блокує не лише вибір моделі вручну, але й автоматичне розв'язання Default
- Default, що розв'язувався б у заборонену модель, отримує fallback на першу дозволену модель у списку
- Проєктні та користувацькі налаштування не можуть розширити allowlist

### `availableModels`
Allowlist моделей, доступних у цій конфігурації. Формат: масив model ID.

## Оновлення — липень 2026: цінова дошка після 9 липня

9 липня 2026 вперше зійшлися публічні релізи трьох фронтир-лабораторій одночасно (Fable 5, GPT-5.6, Grok 4.5), і різниця в ціні за Mtok стала показовою:

| Модель | Вхід/вихід за Mtok |
|---|---|
| Fable 5 | $10 / $50 (з 7 липня — без включення в підписку) |
| GPT-5.6 Sol | $5 / $30 |
| GPT-5.6 Terra | $2.50 / $15 |
| **Sonnet 5** (промо до 31.08.2026) | **$2 / $10** |
| Grok 4.5 | $2 / $6 |
| GPT-5.6 Luna | $1 / $6 |

Fable 5 з 7 липня 2026 остаточно перейшла на pay-per-token без жодного пільгового включення в тижневий ліміт підписки — вона тепер найдорожча модель лінійки Anthropic. Sonnet 5 (дефолт Claude Code) має нативний 1M-контекст і промо-ціну $2/$10 до 31 серпня — найдешевший спосіб отримати великий контекст.

**Практичний висновок**: рекомендацію нижче «Інтерактивні сесії → Default (Fable 5)» варто переглядати під задачу, а не тримати як universal default — для більшості агентних задач з великим контекстом Sonnet 5 дешевша й уже дефолтна модель Claude Code.

## Чому важливо

**Контроль витрат**: Fable 5 коштує $50/M output токенів, Sonnet — значно дешевше. Для автоматизованих задач різниця в 5-10× на реальному використанні.

**Передбачуваність бюджету**: після 15 червня 2026 автоматичні агенти (`claude -p`, GitHub Actions) витрачають кредити з окремого пулу ($20–200/міс). Без обмежень одна важка задача може спустошити місячний пул.

**Безпека**: запобігає випадковому використанню потужних моделей у ненадійних агентних пайплайнах.

## Приклад

```json
// .claude/settings.json (managed — не перевизначається проєктом)
{
  "enforceAvailableModels": true,
  "availableModels": ["claude-sonnet-4-6"],
  "permissions": {
    "allow": ["Bash", "Read", "Write", "Edit"]
  }
}
```

Для інтерактивних сесій — окремий файл або override через CLI:
```bash
claude --model claude-fable-5
```

## Як використати в Meweek

| Контекст | Модель | Причина |
|---|---|---|
| Автоматичні рутини (`claude -p`) | `claude-sonnet-5` | Економія кредитного пулу, промо $2/$10/Mtok |
| Масова обробка (Fitness звіти) | `claude-haiku-4-5-20251001` | Швидко + дешево |
| Інтерактивні сесії розробки | `claude-sonnet-5` за замовчуванням; `claude-fable-5` — точково | Sonnet 5 дешевша й дефолтна в Claude Code з 1M-контекстом |
| Критичні архітектурні рішення | `claude-opus-4-8` або `claude-fable-5` | Явно вказати, коли потрібна максимальна модель |

**Рекомендація**: у `CLAUDE.md` навичок-рутин (daily-digest, weekly-review, Fitness) додати `availableModels` обмеження на Sonnet.

## Пов'язано

- [[Harness Engineering — агентні цикли]]
- [[Claude Code — Рекурсивні субагенти]]

## Джерела

- [Claude Code Changelog v2.1.175](https://code.claude.com/docs/en/changelog)
- [Claude Credit Overhaul June 15 (Digital Applied)](https://www.digitalapplied.com/blog/anthropic-claude-credit-overhaul-june-15-2026)
- [Anthropic June 15 Billing Change](https://codersera.com/blog/anthropic-june-2026-billing-change-claude-code/)
- [Fable 5 pricing production costs — costlens.dev](https://costlens.dev/blog/claude-fable-5-pricing-production-costs)
- [Claude Fable 5 drops from subscriptions — TechTimes](https://www.techtimes.com/articles/319864/20260707/claude-fable-5-drops-subscriptions-tonight-enable-credits-lose-access.htm)
- [GPT-5.6 Goes Public — TechTimes](https://www.techtimes.com/articles/319979/20260709/gpt-56-goes-public-after-12-day-white-house-gate-tests-voluntary-ai-framework.htm)
