# Repository Guidelines

## Project Structure

`index.html` contains the entire Russian-language portfolio, including the project cards, inline CSS, and vanilla JavaScript for the theme toggle. `kufar-pc-monitor.Console.jpg` sits beside it and is linked from the Kufar card. GitHub Pages serves the root of `master`. Keep `.nojekyll` in place so Pages serves the files directly. The local `README.md`, `memory-bank/`, and `.kilo/` are Git-ignored.

## Local Development

- Open `index.html` directly for a quick preview. The page runs without a build or dependency installation.
- Run `python -m http.server 8080` from the repository root and open `http://localhost:8080/` to preview the page over HTTP.
- Run `git diff --check` before committing to catch whitespace errors.

## Coding Style and Naming

Match the existing two-space indentation and use UTF-8 for Russian copy. Use semantic HTML, kebab-case CSS classes such as `.project-index`, and the existing CSS custom properties for light and dark colors. Keep theme code in plain JavaScript and use repository-relative paths for local assets.

When adding a card, follow the existing `<article class="project">` structure. Give it the next `project-N` ID, link `aria-labelledby` to `project-N-title`, and add the corresponding anchor to the header navigation. Update the project count and page metadata as applicable.

## Testing

Use manual browser checks. Preview at desktop and mobile widths, including around the `760px` breakpoint. Follow header anchors and changed links, check the Kufar screenshot and its full-size link, and confirm that the theme toggle works and persists after a reload. Use the keyboard to check the skip link and any changed controls.

## Commits and Pull Requests

Use a short, specific commit subject. Recent commits typically describe the change in Russian, for example `Добавлен спойлер с техническим заданием в 4й проект (Кварта)`. In pull requests, summarize the affected sections, record the manual checks performed, link any related issue, and attach screenshots for visible changes.
