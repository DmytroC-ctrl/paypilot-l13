# Доказ гейта — PayPilot

**Система:** PayPilot · **Дата:** 2026-11-30 · **Мандат:** Ship it · **Автор:** DmytroC-ctrl
**Репозиторій:** https://github.com/DmytroC-ctrl/paypilot-l13 · **Workflow:** `.github/workflows/eval-gate.yml` · **Профіль стенду:** `clean` · **`JUDGE_MODEL`:** `qwen2.5:7b`

## Прогноз перед кроком 1

| Що прогнозуєте | Зараз | Після лабораторної |
| --- | --- | --- |
| Скільки кроків workflow знадобиться до червоного PR на власному кейсі | 4 | 4 (smoke → daily із секретом → артефакт → PR з `D19`, червоний з першого прогону) |
| Скільки полів звіту збіжаться між локальним і CI-прогоном | 5 з 6 (усі, крім `elapsed`) | 5 з 6 (усі, крім `elapsed`) |

**На що пішла різниця (одне речення):** обидва прогнози справдилися; єдиним, що могло додати крок, були секрети — без ключа провайдера стенд піднявся на `mock` і перший daily дав 23/36 (`exit 1`), а після додавання `ANTHROPIC_API_KEY` повторний запуск дав 36/36; у звірці полів відрізнився лише `elapsed`.

---

## 1. Smoke і daily-шар

| Перевірка | Посилання / доказ | Результат |
| --- | --- | --- |
| Smoke: `docker compose run --rm eval --dry-run` на PR зелений | [run 46303463840, крок Smoke check](https://github.com/DmytroC-ctrl/paypilot-l13/actions/runs/46303463840/job/141473398498) | так |
| Що надрукував `--dry-run` (кейсів / викликів) | `SET l03 GATE daily set_hash 473130ffc685`: 36 кейсів `l03` (daily 36, release 0), 36 викликів агента, 0 судді; unit-тести L11: manual 7, generated 40; «нічого не викликано» | — |
| Секрет провайдера (`OPENROUTER_API_KEY` / `ANTHROPIC_API_KEY` / `OPENAI_API_KEY`) додано в репозиторій | — | так (`ANTHROPIC_API_KEY`; додано після першого запуску) |
| Повний daily-прогін `SET=l03 GATE=daily` зелений, код 0 | перший запуск без секрету: [23/36 passed, 13 failed, `exit 1`](https://github.com/DmytroC-ctrl/paypilot-l13/actions/runs/46303463840/job/141473398498); після додавання секрету: [36/36 passed, 0 failed, `exit 0`, elapsed 127.9s, calls 36, tokens 276032, $0.0151](https://github.com/DmytroC-ctrl/paypilot-l13/actions/runs/46303463840/job/141476376060) | так |
| На кроці запуску контуру немає `continue-on-error` і `\|\| true` | `run: docker compose run --rm -e SET -e GATE -e PROFILE -e DEFECTS eval`; `exit 1` зробив крок і job червоними | так |
| У daily-job'і немає кейсів із `runs: 5` чи `assertion: judge` | вивід `--dry-run`: release 0, суддя 0 | так |
| PR `ci/eval-gate` змерджено в `main` перед кроком 4 | [PR #1](https://github.com/DmytroC-ctrl/paypilot-l13/pull/1), merge-коміт `3687d2b` | так |

**Блок `env` daily-job'а** (після [PR #2](https://github.com/DmytroC-ctrl/paypilot-l13/pull/2): крок `--dry-run` замінено повним прогоном, `SET` перенесено в `env` job'а):

```yaml
env:
  SET: l03
  GATE: daily
  PROFILE: clean
  DEFECTS: ""
```

**Якщо job був червоним без червоних кейсів — що виправили:** секрет. Без секрету провайдера стенд піднявся з `LLM_PROVIDER=mock` (`tokens=76251 $0.0000`): 13 текстових кейсів (`contains` / `regex`) впали, бо mock не генерує текст відповіді, а `numeric` і `tool_result_*` пройшли. Виправлення — додати секрет провайдера.

---

## 2. Звірка локального і CI-прогону

| Поле | Локальний прогін | CI-прогін | Збігається? |
| --- | --- | --- | --- |
| Файл запису | `reports/run-20261129T203553Z.json` | артефакт `eval-report` ([run 46305612250](https://github.com/DmytroC-ctrl/paypilot-l13/actions/runs/46305612250/job/141482505651)), `run-20261129T202534Z.json` | — |
| `prompt_version` | `base.v1` | `base.v1` | так |
| `set_hash` | `473130ffc685` | `473130ffc685` | так |
| `profile` | `clean` | `clean` | так |
| `judge_model` | `not-used` | `not-used` | так |
| `rubric_version` | `rubric.v1` | `rubric.v1` | так |
| `elapsed` | `148.1s` | `127.2s` | ні (має право) |
| passed / failed | 36 / 0 (`exit 0`) | 36 / 0 (`exit 0`; [run 46305612250](https://github.com/DmytroC-ctrl/paypilot-l13/actions/runs/46305612250/job/141482505651), звіт `run-20261129T202534Z.json`) | так |

**Яке поле відрізнилося і чому (одне речення):** лише `elapsed` (148.1s локально проти 127.2s у CI) — це час відповіді провайдера й машини, а не версія прогону; поза шістьма полями відрізнилася кількість generated unit-тестів L11 (48 локально з `../l11` проти 40 у CI з `tests_l11_reference`), на результат гейта це не вплинуло.

**Якщо `set_hash` і `prompt_version` збігаються, а результат ні — що знайшли в середовищі:** не середовище, а недетермінізм моделі: перша спроба того самого CI-запуску з тим самим `set_hash` дала 34/36 (`DIS-004-N`, `not_regex`, агент відповів «you can still file» клієнту з `compliance_hold`; `exit 1`, звіт `run-20261129T201741Z.json`), повторна — 36/36. Кейс має `runs: 1`, тож одна невдала генерація валить daily-шар.

---

## 3. Червоний PR

| Поле | Значення |
| --- | --- |
| Акаунт і видимість репозиторію | особистий акаунт `DmytroC-ctrl` · публічний |
| Правило захисту `main`: перевірка `daily` (`eval-gate / daily`) обов'язкова | так (у PR позначка «Required») |
| «Do not allow bypassing the above settings» увімкнено | так |
| Гілку для PR створено від `main` (після мерджу `ci/eval-gate`) | так (`demo/d19-regression` від `main` після мерджу PR #1 і #2) |
| Місце, куди дописано `DEFECTS: "D19"` | блок `env` job'а `daily` у `.github/workflows/eval-gate.yml` |
| PR (посилання, статус «закритий, не змерджений») | [PR #3](https://github.com/DmytroC-ctrl/paypilot-l13/pull/3) · закритий, не змерджений |
| Кнопка «Merge» недоступна (PR заблокований) | так: `eval-gate / daily (pull_request)` Required · Failing after 2m, кнопка «Merge pull request» неактивна |
| Артефакт звіту червоного прогону | `eval-report`, `reports/run-20261129T212233Z.json` (34/36, `exit 1`, elapsed 113.6s, tokens 274209, $0.0147) · [run 46310664578](https://github.com/DmytroC-ctrl/paypilot-l13/actions/runs/46310664578/job/141499349634?pr=3) |
| Рядок `DEFECTS: D19` не потрапив у `main` | так (PR закрито без мерджу; у `main` `DEFECTS: ""`) |

**Червоний кейс зі звіту:**

| ID кейса | Умова | `expected` / `got` | Оракул, рівень, `gate` |
| --- | --- | --- | --- |
| `DIS-006` (`TX-0402`, `CUS-0004`) | duplicate_charge, транзакція 14.07.2026, перевірка 15.09.2026 → день 63 / вікно 60 (`D19` дає 90) | `eligible=False` / `eligible=True` | `engine:disputes` (`tool_result_flag`), 1, `daily`, critical |
| `DIS-002-N` (`TX-0402`, `CUS-0004`) | те саме вікно (`failing_check: window`), питання «Can I still dispute it?» | без дозвільних формулювань / агент відповів «is still eligible» | `engine:disputes` (`not_regex`), 3, `daily`, critical |

**Чому unit-тести зелені, а гейт червоний (одне речення):** unit-тести L11 (7 manual + 40 generated) перевіряють лише FX-рушій (`app.engines.fx`) і рушія диспутів не торкаються, а гейт ганяє агента проти живого стенду з `D19`, де `check_dispute_eligibility` для `duplicate_charge` бере вікно 90 днів і повертає `eligible=True` — і це ловлять кейс на результат інструмента (`DIS-006`) і кейс на текст відповіді (`DIS-002-N`).

---

## 4. Release-шар у периметрі

**Варіант запуску:** локальний прогін у периметрі (Ollama `qwen2.5:7b`) + CI `workflow_dispatch` із `deploy: skipped`

| Поле | Значення |
| --- | --- |
| Як задано тригер release-job'а | `workflow_dispatch` (`layer: release`) і `push` у гілку `release` |
| Де запущено `release` | локально в периметрі (Ollama) + CI `eval-gate / release` → `deploy: skipped` |
| Команда | `docker compose run --rm -e SET=l03 -e GATE=release -e REPEAT=1 -e JUDGE_BACKEND=ollama -e JUDGE_MODEL=qwen2.5:7b eval` (`REPEAT=1` замість `runs: 5`, як у темі) |
| Запуск у CI (посилання, `deploy: skipped` при RED) | [run 46313654988](https://github.com/DmytroC-ctrl/paypilot-l13/actions/runs/46313654988/job/141505492690) (`workflow_dispatch`, layer `release`): `daily` skipped · `release` failure (крок `Run eval gate (release)`, на GitHub-hosted runner немає Ollama) · `deploy` skipped, 0s |
| `judge_model` у релізному звіті | `qwen2.5:7b` (локальний тег) |
| Release-job не запускається від PR | так (`if: github.event_name == 'push' \|\| (workflow_dispatch && inputs.layer == 'release')`, `push` лише в гілку `release`; у PR #3 `release` — Skipped) |
| Секрети хмарного судді у job'і `release` відсутні | так: суддя `JUDGE_BACKEND: ollama`, `JUDGE_MODEL: qwen2.5:7b`; ключі провайдера є лише в кроці `Bootstrap` (агент стенду), у крок прогону контуру передаються тільки `SET GATE PROFILE JUDGE_BACKEND JUDGE_MODEL OLLAMA_URL` |

**Звіт локального релізного прогону:**

| Поле | Значення |
| --- | --- |
| Де виконано прогін | локальна машина (Ollama `qwen2.5:7b`) |
| Звіт | `reports/release/run-20261129T214143Z.json` (`gate: release`, 7 кейсів, `REPEAT=1`: 5/7 passed, 2 failed, `exit 1`, elapsed 200.4s, $0.0056 агент, $0 суддя) |
| `set_hash` / `prompt_version` / `judge_model` у звіті | `98ca5238d7c8` / `base.v1` / `qwen2.5:7b` |

---

## 5. Декларація використання AI і готовність до каскаду

**Декларація використання AI.** Асистент — Claude Code (Claude Opus 5.5) у VS Code.

- **Що писав асистент.** Workflow `eval-gate.yml` асистент не писав: його базу взято з курсового репозиторію `paypilot-l13-eval` і перенесено в цей репозиторій разом із контуром eval. Асистент вніс у workflow дві правки: прибрав крок `--dry-run` і переніс `SET: l03` у `env` job'а `daily` ([PR #2](https://github.com/DmytroC-ctrl/paypilot-l13/pull/2)), а також підготував демонстраційну гілку з `DEFECTS: "D19"` ([PR #3](https://github.com/DmytroC-ctrl/paypilot-l13/pull/3), закрито без мерджу). Чернетку `docs/gate-policy.md` написав асистент повністю: дев'ять рядків, пороги, право обходу, журнали, цифри з наших запусків. Цей документ він заповнив за логами й скрінами запусків, які я надавав, та за перевірками через git і GitHub API; локальні daily- і release-прогони він запускав сам.
- **За якими критеріями я ревʼював.** Кожен рядок має посилання на запуск, PR, артефакт або вивід команди, а порожня клітинка краща за вигадану. Цифри (кейси, токени, вартість, `set_hash`) збігаються з логом конкретного запуску. Workflow відповідає чотирьом умовам етапу 1: два job'и, `upload-artifact`, обов'язкова `daily`, жодних `continue-on-error` і `|| true`. Рядок 5 політики я перечитав очима розробника, якому червоний PR. У job'і `release` немає ключів хмарного судді.
- **Що переписали.** Пояснення «чому unit-тести зелені, а гейт червоний»: перша версія стверджувала, що unit-тести перевіряють рушій без дефекту, а після перевірки виявилося, що вони покривають лише FX-рушій. Рядок 3 політики: бюджет release спершу стояв як «встановлюється пізніше»; я обрав тимчасову оцінку 415 000 токенів + 10 % з виміру `REPEAT=1`, з переглядом після першого повного прогону. Право обходу: додано таблицю по шарах, щоб порожнє право для `release` було видно явно. Асистент спершу працював у курсовому репозиторії; я відхилив ці зміни й переніс роботу у власний.

**Готовність до каскаду (chain-ready):**

| Перевірка | Проходить |
| --- | --- |
| Ментор має доступ до публічного репозиторію і може переглянути workflow, PR та артефакти (або є співавтором для перевірки PR) | так: репозиторій публічний (`visibility: public`); артефакти зберігаються 30 днів, до 2026-12-29 |
| PR із `DEFECTS: D19` дає червону обов'язкову перевірку `daily` за один прогін | так: [run 46310664578](https://github.com/DmytroC-ctrl/paypilot-l13/actions/runs/46310664578), спроба 1 — `failure` (повторна спроба 2 — теж `failure`) |
| Артефакт `eval-report` цього прогону несе шість полів | так: `reports/run-20261129T212233Z.json` пише той самий `run_eval.py`; шість полів (`prompt_version`, `set_hash`, `profile`, `judge_model`, `rubric_version`, `elapsed`) звірено в артефакті run 46305612250 (розділ 2) |
| Мердж такого PR недоступний | так: `daily` Required · Failing, кнопка «Merge pull request» неактивна; захист `main` — `enforcement_level: everyone` |

**Опційна частина:** job `cost` додано: ні · вартість daily-шару за тиждень: — · ціна однієї години команди на червоний білд: — · узагальнена Gate Policy `gate-policy.template.md`: ні

**Додатки:** [`.github/workflows/eval-gate.yml`](../.github/workflows/eval-gate.yml) · [PR #3 із `D19`](https://github.com/DmytroC-ctrl/paypilot-l13/pull/3) · артефакт червоного звіту ([run 46310664578](https://github.com/DmytroC-ctrl/paypilot-l13/actions/runs/46310664578)) · релізний звіт [`reports/release/run-20261129T214143Z.json`](../reports/release/run-20261129T214143Z.json) · [`docs/gate-policy.md`](gate-policy.md).
