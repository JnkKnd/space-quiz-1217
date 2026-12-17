# Project Instructions

## Language
- Always communicate with the user in Japanese.
- All application UI text must be in Japanese.
- This includes buttons, labels, questions, answers, feedback messages, and instructions.
- Keep source code identifiers and technical terms in English where appropriate.

## Development
- Follow the user's requirements regardless of whether prompts are written in English or Japanese.
- Preserve existing functionality when making changes.

## Running and Checking
- Open `index.html` directly in a browser using a `file://` URL. Keep it usable without a server or external dependencies.
- Focused smoke check: reload, answer the first question with `1969年`, and confirm one correct answer, progress of 1/10, green feedback, and locked choices. Advance and choose `ニール・アームストロング` for the second question; confirm the score stays at one and red shake feedback explains the correct answer.
- Full smoke check: complete all 10 questions with mixed answers; verify the final score, emoji, answer review, and restart reset. Check light and dark themes with `?scoutTheme=light` and `?scoutTheme=dark`.
- Check Tab/Shift+Tab navigation and Enter/Space activation when keyboard automation is available. DOM focus checks alone do not verify actual keyboard operation.

## Architecture
- `index.html` contains all markup, CSS, inline SVG artwork, question data, and plain JavaScript. Keep the application self-contained in this file.
- `renderQuestion()` builds choices; `selectAnswer()` locks answers and updates feedback, score, and progress; `showResults()` builds the result and review. The restart handler resets the shared `current`, `score`, `answered`, and `responses` state.
- `questions` entries use `category`, `question`, four `options`, a zero-based `answer` index, and `explanation`. Keep 10 questions; totals and result thresholds are also encoded in markup and rendering.

## UI Conventions
- Use existing `--cp-*` CSS variables for component and SVG colors. Theme palettes live in `:root` and `html[data-theme="dark"]`; `syncTheme()` handles the query override and system color preference.
- Preserve the centered 560px maximum-width column and sans-serif body. Scope mission-control header styling under `.mission-display`; `.eyebrow` is also used on the results screen.
- Preserve native buttons, status announcements, and focus movement: answer to next button, then question heading, and finally results heading. Keep reduced-motion support and text/symbol feedback alongside green/red colors.
