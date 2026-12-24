# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Current state

- The site is a single static file, `index.html`, with inline `<style>`. No JavaScript, external libraries, CDNs, or web fonts are used; keep it that way.
- Open `index.html` directly in a browser to preview. There is no build, lint, or test setup.
- Language switching is CSS-only: two hidden radio inputs (`#lang-en`, `#lang-ko`) must stay direct siblings of `.page`. Each piece of bilingual text is a `<span class="en">` / `<span class="ko">` pair, and the active language is chosen through `:checked ~ .page` selectors. The page always starts in English, and `<html lang="en">` is fixed.
- Project cards 2 and 3 are placeholders, and JangDan has no link yet. HTML comments mark where links and details go.
