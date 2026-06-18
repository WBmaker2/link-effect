# LinkEffect Classroom Upgrades Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add the requested learning, teacher-authoring, difficulty, mobile, reporting, and accessibility/design upgrades to the single-file LinkEffect classroom app.

**Architecture:** Keep the app as one runnable `index.html` file. Extend the existing `datasets`, `state`, render helpers, and feedback flow without adding a build system. Use localStorage for teacher-created custom sets and learner history so the app still works offline after the initial Tailwind CDN load.

**Tech Stack:** HTML, CSS, vanilla JavaScript, Tailwind CDN already present, localStorage, SVG connection layer.

---

## File Structure

- Modify: `index.html`
  - Add controls and panels for subject filtering, difficulty, teacher mode, audio/high-contrast options, mobile pair chips, hints, explanations, and learning report.
  - Extend data items with optional `hint`, `explanation`, and `subject` metadata.
  - Add localStorage-backed custom dataset CRUD/import/export.
- Create: `docs/superpowers/plans/2026-06-18-linkeffect-classroom-upgrades.md`
  - This plan.

This project is not currently a Git repository, so task "commit" steps are replaced with explicit verification notes.

---

### Task 1: Learning Scaffolds And Report

**Files:**
- Modify: `index.html`

**Requirements:**
- Add a visible "힌트 보기" control near the existing TIP area.
- When no cause is selected, the hint should invite the learner to select a cause first.
- When a cause is selected, show a short item-specific hint if present, otherwise show a generic cause/effect thinking prompt.
- When the learner connects a wrong pair and checks answers, show a soft feedback message that includes the selected cause's hint.
- When a pair is correct, show an explanation for that pair in a "배운 점" area.
- Track each check attempt in memory and show a simple learning report with:
  - completed set count
  - correct pair count
  - wrong attempt count
  - recent missed cause/effect text
  - copyable report text for teachers
- Keep all existing score, chance, reset, success modal, and confetti behavior working.

**Suggested implementation details:**
- Add `state.learnedExplanations = new Map()`, `state.wrongHistory = []`, and `state.completedSets = new Set()`.
- Add `getItemById(id)`, `getSelectedHint()`, `recordWrongAttempt(causeId, effectId)`, `updateLearningPanel()`, and `buildReportText()`.
- Store report summary in DOM elements rather than recomputing by reading card text.
- Use Korean, elementary-friendly wording.

**Verification:**
- Open the app.
- Select a cause and click "힌트 보기"; expected: hint text appears.
- Connect a wrong pair and click "정답 확인"; expected: chance decreases, wrong connection clears, toast/panel gives a hint.
- Connect a correct pair and click "정답 확인"; expected: score increases by 10 and the explanation appears in "배운 점".
- Complete a set; expected: completed set count increases and success modal still appears.

---

### Task 2: Teacher Custom Set Editor

**Files:**
- Modify: `index.html`

**Requirements:**
- Add a "교사용" toggle or button that opens a teacher panel without covering the whole game.
- Teacher panel must support:
  - creating a custom set title, guide, subject, and 3 to 6 cause/effect pairs
  - optional hint and explanation per pair
  - saving to localStorage
  - loading saved custom sets into the normal set picker
  - deleting saved custom sets
  - exporting custom sets as JSON text/file-friendly content
  - importing custom sets from pasted JSON
- Custom sets must behave exactly like built-in sets in play mode.
- If imported data is malformed, show a friendly validation message and do not break the app.
- Generated IDs should be stable enough for one saved set, using a slug prefix and pair index.

**Suggested implementation details:**
- Use localStorage key `linkEffect.customSets.v1`.
- Add `builtInDatasets` and derive `datasets = [...builtInDatasets, ...customSets]`, or retain `datasets` as mutable and reload it from helper functions.
- Use `<dialog>` only if styling and fallback are simple; otherwise use an inline panel with `hidden`.
- Keep import/export text in a `<textarea>`.

**Verification:**
- Create a custom set with three pairs, save it, choose it in the set picker, and connect all answers.
- Reload the page; expected: saved custom set remains.
- Delete the set; expected: it disappears from the picker.
- Paste invalid JSON; expected: friendly error without console errors.

---

### Task 3: Difficulty, Subject Navigation, Mobile Pair Chips, And Design Options

**Files:**
- Modify: `index.html`

**Requirements:**
- Add subject filter chips/tabs for all, 과학, 국어, 사회, 생활.
- Add difficulty selection:
  - 쉬움: first 3 pairs from the set
  - 보통: first 4 pairs
  - 어려움: up to 6 pairs if available; if a set has fewer than 6 pairs, use all available pairs
- Update progress text to reflect filtered set count and current difficulty.
- Keep score keys stable by including set identity and item ID.
- Add mobile-friendly pair chips showing connected pairs as short numbered labels below the play zone; they should update when connections change and help learners understand lines on small screens.
- Add accessible design toggles:
  - 글자 크게
  - 고대비
  - 소리
- Audio feedback should use Web Speech API or a simple Web Audio beep if speech is unavailable, and should be off/on by the toggle.
- Do not add decorative clutter; keep the app classroom-friendly and readable.

**Suggested implementation details:**
- Add `state.subjectFilter`, `state.difficulty`, `state.largeText`, `state.highContrast`, and `state.soundEnabled`.
- Add `getFilteredDatasets()`, `getCurrentSet()`, and `getCurrentItems()` helpers so rendering and checking use the active difficulty slice.
- Add `data-subject` to datasets.
- Use CSS classes on `body` for high contrast and large text.

**Verification:**
- Change subject filter; expected: picker only shows matching sets and play resets to a valid set.
- Change difficulty; expected: card count changes to 3, 4, or up to 6.
- Make one connection on mobile width; expected: pair chip appears and no horizontal overflow.
- Toggle large text/high contrast; expected: visible change without layout break.
- Toggle sound and check answers; expected: feedback sound/speech happens without console errors.

---

### Task 4: Final Integration QA

**Files:**
- Modify if needed: `index.html`

**Requirements:**
- Verify the full app works end to end after Tasks 1 to 3.
- Fix regressions found in browser testing.
- Make sure no visible text overlaps on desktop or mobile.
- Make sure custom sets, difficulty, subject filter, hints, explanations, report, and reset all work together.

**Verification:**
- Run a syntax check on the JavaScript embedded in `index.html` or load the page in a browser and check console errors.
- Use a local static server to test desktop and mobile viewports.
- Simulate:
  - wrong answer path
  - partial correct path
  - full success path
  - reset path
  - next set path
  - custom set save/load/delete path
  - invalid import path
  - subject filter and difficulty path

