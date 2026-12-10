# Карточки слов: приоритет новых — план

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Новые и забытые слова идут в карточках раньше старых; команда `vocab known` отмечает слова уроков выученными.
**Architecture:** Порядок задаётся в `Store.dueWords` (memory + Supabase); команда — в `cli/commands.ts`, использует `Store.updateWordBox` и константы `src/learn/srs.ts`.
**Tech Stack:** TypeScript, vitest, Supabase.
**Spec:** `docs/superpowers/specs/2026-12-10-word-cards-priority-design.md`

## Global Constraints
- Порядок `dueWords`: `box` ↑, затем `lessonNo` ↓, затем `dueAt` ↑; фильтр `dueAt ≤ now` и `limit` прежние.
- `vocab known --lessons A-B` (или одно число `A`): `box = MAX_BOX`, `dueAt = now + BOX_INTERVAL_DAYS[MAX_BOX] дней`; вывод `Отмечено выученными: N слов (уроки A–B)`; без/с неверным `--lessons` — ошибка и код 1.

## Review Focus
1. Слово урока 5 в box 1 обгоняет слово урока 1 в box 1 с более ранним сроком. Тест в Task 1.
2. `vocab known` не трогает слова вне диапазона. Тест в Task 2.

---

### Task 1: Порядок `dueWords`
**Files:** Modify `src/store/memory.ts`, `src/store/supabase.ts`, `src/store/types.ts` (комментарий у `dueWords`). Test: `tests/store/contract.ts`.
- [ ] Тест `dueWords puts lower boxes and newer lessons first`: слова (box 2, урок 1, срок раньше всех), (box 1, урок 1), (box 1, урок 5), (box 0, урок 3) — все созрели → порядок: box0/ур3, box1/ур5, box1/ур1, box2/ур1; `limit 2` → первые два.
- [ ] RED → реализовать (Supabase: `.order('box').order('lesson_no', { ascending: false }).order('due_at')`) → GREEN, `npm test`, typecheck.
- [ ] Commit `feat(store): due words prefer new and forgotten, newer lessons first`.

### Task 2: `vocab known --lessons`
**Files:** Modify `cli/commands.ts` (подкоманда в `case 'vocab'`, `USAGE`). Test: `tests/cli/commands.test.ts`.
- [ ] Тесты: слова уроков 1, 3, 5 → `vocab known --lessons 1-4` меняет только 1 и 3 (box 6, dueAt +32 дня), печатает `Отмечено выученными: 2 слов (уроки 1–4)`; `--lessons 2` работает; без `--lessons` и с `--lessons x` → код 1.
- [ ] RED → реализовать → GREEN, `npm test`, typecheck.
- [ ] Commit `feat(cli): vocab known marks lessons' words as learned`.
