# Contributing

Thanks for your interest in RIKO PRIYO // TIME OS.

## How to contribute

1. Fork the repository and create a feature branch: `git checkout -b feat/your-feature`.
2. Keep changes focused — one concern per PR.
3. Test by opening `index.html` in a browser (or via a static server) and confirm no console errors.
4. Run Lighthouse (Accessibility / Best Practices / SEO) and keep scores at 100 where possible.
5. Open a pull request describing the change and screenshots if visual.

## Style

- Single-file app: HTML, CSS (in `<style>`), and JS (in `<script>`) all live in `index.html`.
- Follow the existing neobrutalist token system (`--neo-*`, `--bg-*`, `--text-*`).
- Respect `prefers-reduced-motion` for any new animation.
- Add `aria-*` attributes for interactive elements and keep keyboard support.

## Reporting bugs

Open an issue with reproduction steps, browser/OS, and (if possible) a console screenshot.
