# Changelog

Notable changes to Markdown Glass, newest first. Each release's section
becomes the RPM and Debian changelog entries, the release notes shown in
software centres (AppStream), and the GitHub release text, so write for
people using the application.

Format: a `## [version] - YYYY-MM-DD` heading, an optional one-line summary,
then `- ` bullet points (wrapped lines indented by two spaces). Work in
progress goes under `## [Unreleased]`, which is not published.

## [Unreleased]

- The `SHA256SUMS` file of a release now lists the `.deb` packages under the
  names they download as.

## [0.2.1] - 2026-12-26

- Adds packages for Fedora 45 and openSUSE Leap 16.1. Fedora 43, now past its
  end of life, no longer gets one.
- Fixes a memory safety flaw in the markdown parser (GHSA-84x9-qqwv-3w4q),
  where a crafted footnote reference could make stray memory appear in the
  document.
- Known issue from the updated parser: in square brackets starting with `^`
  that match no footnote, text after code, HTML or a line break is not shown.

## [0.2.0] - 2026-10-19

- Very large documents open about three times faster and re-flow after a
  window resize about five times faster, using several processor cores.
- A document opening in a new window appears straight away at the window's
  width, instead of first in a narrow column.
- Turning the document preview on or off, or resizing a window that stays
  wider than the reading width, moves the text at once instead of after a
  pause.

## [0.1.0] - 2026-10-06

First release.

- Shows markdown files the way GitHub does: tables, task lists, footnotes,
  strikethrough, autolinks, images and a common subset of raw HTML.
- Syntax highlighting for code blocks that name a language.
- Copy buttons on code blocks and inline code.
- Outline sidebar, document preview in place of the scrollbar, find, zoom
  and tabs.
- Optional reading width limit and code block wrapping.
- Remote images stay blocked until you allow them.
- Animated GIF and WebP images, with an option to stop them.
- Opens the file in your text editor, and reloads when it changes on disk.
- Printing and print preview.
- Packages for Fedora, AlmaLinux, openSUSE, Debian and Ubuntu, and an
  AppImage for everything else.
