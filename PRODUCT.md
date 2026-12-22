# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Michael Deimel writes the site first for himself: a public notebook for thinking and remembering. Readers
are fellow developers who arrive through a link or a search, friends and acquaintances who want to know what
Michael is up to, and future employers or clients checking who he is.

## Product Purpose

deimel.de is Michael's personal site and blog. It exists so he can publish short, honest writing with as
little friction as possible. Success means Michael actually writes most days: a thing learned, a book, a
podcast, or a longer article. A skipped day is fine.

## Positioning

A small personal site in the spirit of [sive.rs](https://sive.rs/): plain pages and the author's own words,
kept up for years. The words matter more than the design.

## Operating Context

- Michael writes Markdown in an editor and pushes it. Every change goes through a pull request, which he
  reviews and merges into `master`. A merge to `master` goes live.
- An AI assistant may draft posts from Michael's voice messages as pull requests. It never merges.
- Readers use phone and desktop, in light and dark mode.

## Capabilities and Constraints

- Jekyll on GitHub Pages, served at https://deimel.de. Only plugins that GitHub Pages supports.
- Pages: home (Michael in 10 seconds, newest articles, newest notes, projects, contact), `/about`, `/now`
  and `/uses` (both show when they were last updated), and `/blog` with the posts from 2012 to 2020 in an
  archive.
- Each post has a `kind`: `daily`, `book`, `podcast` or `article`.
- Own layout, one CSS file, light and dark mode, no JavaScript.
- Published post URLs never change.
- No search, comments, tags or analytics.
- The daily notes do not replace Michael's separate Today I Learned (`til`) repository.
- Undecided: which projects the home page lists (draft: Podi, Today I Learned, Chickenhouse), and how
  `atom.xml` keeps serving existing feed subscribers.

## Brand Commitments

- English, in Michael's own words and opinions. Never invent facts, experiences or opinions.
- The repository and its pull requests are public. Leave out details about customers, colleagues and
  family, and hostnames, IP addresses, versions and security setup.
- Footer contact: email, GitHub, LinkedIn, Xing, RSS. No X link.

## Evidence on Hand

- The posts from 2012 to 2020 in `_posts/`.
- No texts yet for home, `/about`, `/now` or `/uses`. They come from Michael's own words; do not draft them
  from guesses.

## Product Principles

1. Writing beats building: anything that makes publishing slower is out.
2. Plain and durable: pages and URLs should still work in ten years.
3. Honest words only: nothing on the site is invented.
4. Less is the feature: no search, comments, tags, analytics or JavaScript.
