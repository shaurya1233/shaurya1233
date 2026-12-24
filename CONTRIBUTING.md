# Contributing

Thank you for taking an interest in this personal profile and portfolio repository. Contributions are welcome when they improve correctness, accessibility, performance, documentation, or maintainability.

## Before changing things

- For a substantial change, open an issue or discussion first so the scope can be understood.
- Keep the visual system coherent: deep neutral surfaces, restrained green/cyan accents, readable contrast, and deliberate spacing.
- Do not add unverified achievements, project metrics, qualifications, testimonials, or contact details.
- Do not add tracking, API credentials, passwords, private tokens, or third-party scripts without an explicit need and clear disclosure.

## Development conventions

- Use semantic HTML and preserve a logical heading hierarchy.
- Keep CSS organized by component or page section; prefer design tokens over one-off values.
- Use plain JavaScript unless a dependency has a clear, documented benefit.
- Keep all local asset paths relative to the repository root and preserve exact filename casing.
- Write original SVG artwork with valid XML, a `viewBox`, and accessible titles/descriptions where useful.
- Respect `prefers-reduced-motion` and make controls keyboard-operable.
- Avoid decorative controls that appear interactive but do nothing.

## Testing before a pull request

1. Run `node --check script.js` when Node.js is available.
2. Parse the HTML and SVG files, and check local asset references.
3. Open the site at a narrow phone width and a desktop width when a browser is available.
4. Check the mobile navigation with a keyboard, including Escape and link activation.
5. Confirm that the content remains understandable when JavaScript is disabled.
6. Update `FILE_INVENTORY.md`, `QUALITY_CONTROL.md`, and `CHANGELOG.md` when the delivered structure or behavior changes.

## Pull requests

Use a focused branch and small commits. In the pull request description, explain the problem, the change, and the tests actually performed. Include screenshots for meaningful visual changes when practical. Do not claim checks that were not run.

This repository is a personal project; contribution guidelines do not imply that a formal community or support process exists.
