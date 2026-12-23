# Шаблон веб-застосунку для роботи з AI-агентом

Стартовий набір для нового проєкту: правила для агента, процес розробки фіч і підібрані скіли. Коду тут немає, стек будь-який: його обираємо на старті.

**Ідея проста:** агент спершу зʼясовує, що робимо, потім погоджує план, пише найменшу достатню зміну й сам її перевіряє. Рішення, перегляд коду й коміт — за тобою.

## Що потрібно

- [Claude Code](https://claude.com/claude-code) і git;
- Node.js 18+ — для встановлення й оновлення скілів;
- розширення Claude in Chrome — для перевірки інтерфейсу в браузері.

## Швидкий старт

```bash
git clone --depth 1 https://github.com/Phokoos/ai-site-template.git my-app
cd my-app
rm -rf .git && git init
claude
```

Далі в Claude Code:

1. **`/sdd init`** — агент розпитає про продукт, ролі, дані, інтеграції та стек. Після твого підтвердження створить `context/`, заповнить `AGENTS.md`, доповнить `.gitignore` і `.editorconfig` під стек та замінить цей README на опис проєкту. Потім підбере скіли під обраний стек: спершу офіційні, від авторів технології. Встановить лише ті, які ти погодиш.
2. **`/sdd <topic>/<feature>`** — перша фіча, наприклад `/sdd checkout/promo-code`.

Ідея ще сира? Почни з `/grill-me`: агент ставитиме питання, доки вона не стане зрозумілою.

## Процес

```text
/sdd init   один раз на проєкт

Spec ──✋──> Plan ──✋──> Build ────> Review ──✋──> ти: перегляд коду й коміт
                           ↑___________|
                       виправлення, до 3 раундів
```

✋ — агент зупиняється й чекає твого підтвердження.

| Етап | Що відбувається | Файл |
|---|---|---|
| **1. Spec** | Вимоги, межі, відповіді на питання, критерії приймання `AC-1`, `AC-2`… | `spec.md` |
| **2. Plan** | Кроки, файли, ризики; для кожного критерію — своя перевірка | `plan.md` |
| **3. Build** | Код, тести, лінт, білд, перевірка в браузері | результати в `plan.md` |
| **4. Review** | Два незалежні ревʼю, виправлення, підготовка до твого перегляду | `review.md` |

Файли лежать у `docs/<topic>/<feature>/`. Тема — це частина продукту чи логіки сторінки: `checkout`, `profile`, `search`. Перервану фічу можна продовжити тією самою командою: агент знайде етап за статусами у файлах.

**Після Review** у `review.md` на тебе чекають 3–5 місць, які варто глянути насамперед, список неперевіреного, відкладені спрощення й готовий текст коміту.

**Швидкий режим.** Правка тексту чи дрібний фікс ідуть без файлів: короткий план у чаті, твоє «ок», зміна, перевірка.

## Скіли

### Працюють у процесі

| Скіл | Для чого | Етап | Джерело |
|---|---|---|---|
| `sdd` | сам процес | усі | [Phokoos/simple-sdd](https://github.com/Phokoos/simple-sdd), адаптований |
| `grilling` | інтервʼю, щоб прояснити вимоги | Init, Spec | [mattpocock/skills](https://github.com/mattpocock/skills) |
| `ponytail` | найменша повна зміна, без зайвого коду | Plan, Build | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| `frontend-design` | візуальний напрям, типографіка | Spec, Build (UI) | [anthropics/skills](https://github.com/anthropics/skills) |
| `bento` | сітки з карток; кольори й шрифти — з проєкту | Spec, Build (UI) | [bergside/awesome-design-skills](https://github.com/bergside/awesome-design-skills), адаптований |
| `emil-design-eng` | полірування інтерфейсу | Build (UI) | [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| `code-review` | баги у зміні | Review | вбудований у Claude Code |
| `ponytail-review` | ризики, навантаження, тести, зайвий код | Review | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| `ponytail-debt` | список відкладених спрощень `shortcut:` | Review | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| `web-design-guidelines` | доступність і best practices | Review (UI) | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) |

### Запускаєш ти

| Команда | Для чого | Коли |
|---|---|---|
| `/grill-me` | обговорити сиру ідею | до Spec |
| `/improve-animations` | аудит анімацій | раз на місяць, якщо вони є |
| `/ponytail-audit` | якість усього репозиторію | раз на місяць |
| `/security-audit` | аудит безпеки | раз на місяць, перед релізом і після змін в авторизації, оплаті, файлах чи персональних даних |

На етапі Review агент нагадає про аудит, якщо минуло понад 30 днів. Дати зберігаються в `context/01-current-state.md`.

### `security-audit` ставимо окремо

Він великий і потрібен зрідка, тому живе глобально, а не в шаблоні:

```bash
git clone https://github.com/cloudflare/security-audit-skill.git ~/src/security-audit-skill
mkdir -p ~/.claude/skills
cp -rL ~/src/security-audit-skill/skills/security-audit ~/.claude/skills/security-audit
```

Щоб він запускався лише по команді, додай у `~/.claude/skills/security-audit/SKILL.md` після рядка `name:` рядок `disable-model-invocation: true`.

Повний аудит середнього проєкту, за даними авторів, триває 1–2,5 години й коштує $17–51. Вони радять запускати його в контейнері та з папки поза репозиторієм, який перевіряєш.

### Оновлення скілів

```bash
npx skills check -p     # що можна оновити
npx skills update -p    # оновити
```

`sdd` і `bento` адаптовані під шаблон, тому їх немає в `skills-lock.json` і ця команда їх не чіпає.

## Що де лежить

```text
AGENTS.md            правила для агента, стек, команди перевірок
CLAUDE.md            посилання на AGENTS.md
dev-notes.txt        твої нотатки на ходу, не в git
skills-lock.json     версії встановлених скілів
.agents/skills/      скіли
.claude/skills       симлінк на .agents/skills

context/             зʼявляється після /sdd init
  00-brief.md          ТЗ
  01-current-state.md  що зроблено, що в роботі, дати аудитів

docs/                зʼявляється з першою фічею
  <topic>/README.md    як тема працює зараз
  <topic>/<feature>/   spec.md, plan.md, review.md
```

**`dev-notes.txt`** — для деталей, які виникають на ходу. Пишеш лише ти, агент читає файл перед кожною задачею й ніколи його не змінює. Файл створює `/sdd init`. Паролі й ключі сюди не пиши: для них є `.env`.

## Головні правила

- Поведінку продукту, тексти й візуал агент не вигадує, а питає.
- Код — лише після погоджених `spec.md` і `plan.md`, крім швидкого режиму.
- Агент не комітить і не пушить без прямого прохання.
- Агент показує реальний результат перевірок, а чого не перевірив — так і пише.

Повний текст — в [AGENTS.md](AGENTS.md), деталі етапів — у [`.agents/skills/sdd/`](.agents/skills/sdd/SKILL.md).

## Гілки

- `main` — цей шаблон, для веб-застосунків.
- `web-site-old-template` — попередній шаблон для сайтів, з процесом на 8 етапів.
