# Dikshya Paudel — Personal Profile

A responsive, single-file profile webpage for a software engineer. All styling and JavaScript are included in `index.html`.

## Features

- Responsive desktop and mobile layouts
- Light/dark icon toggle with the theme saved in `localStorage`
- Animated skill bars with percentage labels
- Single-pass typing animation with reduced-motion support
- Copy email button with clipboard fallback and accessible feedback

## Screenshots

### Desktop

![Desktop profile layout](Desktop.png)

### Mobile

<img src="mobile.png" alt="Mobile profile layout" width="320">

## Open the project

Double-click `index.html` to open it in your browser. No installation or server is required.

## What I tested

- Checked theme persistence and toggle labels with JavaScript tests.
- Checked clipboard success, fallback and failure paths with simulated browser APIs.
- Reviewed mobile layout rules and HTML reading order.
- Checked keyboard focus styles, reduced-motion behavior and repeated copy announcements in the source.

Visual layout and screen-reader announcements still depend on the browser and assistive technology.
