# Image Gallery

[![Quality](https://img.shields.io/github/actions/workflow/status/pavley-mousa/codealpha_tasks_image_gallery/quality.yml?branch=main&label=quality)](https://github.com/pavley-mousa/codealpha_tasks_image_gallery/actions/workflows/quality.yml)
![HTML5](https://img.shields.io/badge/HTML5-structure-orange?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-styling-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=111827)

A responsive, frontend-only image gallery for adding, browsing, searching, and organizing images directly in the browser.

## Live Demo

**[Open the live image gallery](https://codealphatasksimagegallery.vercel.app/)**

The production site is automatically updated from the `main` branch.

## Features

- **Built-in demo collection:** 18 locally stored SVG demo images.
- **Add images:** Use an image URL or upload an image from your device.
- **Gallery management:** Add, edit, and delete gallery entries.
- **Search and filters:** Search captions and filter gallery content.
- **Sorting:** Browse items from newest to oldest or oldest to newest.
- **Lightbox viewer:** Open images in a focused viewer with previous/next navigation.
- **Keyboard navigation:** Navigate the viewer using the keyboard.
- **Localization:** English and Arabic interface with right-to-left support.
- **Appearance:** Dark, light, and system theme options.
- **Customization:** Update the gallery's branding and interface content.
- **Browser persistence:** Manually added entries are stored in `localStorage`.

## Technology Stack

- HTML5
- CSS3
- Vanilla JavaScript
- Browser `localStorage`

## Project Structure

```text
.
├── index.html       # Gallery interface and dialogs
├── style.css        # Layout, themes, and responsive styles
├── script.js        # Gallery behavior and local persistence
├── demo/            # 18 fictional SVG demo images
└── README.md
```

## Run Locally

No package installation or build step is required.

```bash
git clone https://github.com/pavley-mousa/codealpha_tasks_image_gallery.git
cd codealpha_tasks_image_gallery
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in your browser.

## Storage and Scope

- The application is frontend-only and does not connect to a backend or database.
- Gallery entries are saved in the current browser using `localStorage`.
- Data is not synchronized across browsers or devices.
- The bundled demo images are fictional local assets used to demonstrate the gallery interface.

## Validation

GitHub Actions checks the JavaScript file for syntax errors on pushes and pull requests targeting `main`.

---

**Author:** [Pavley Mousa](https://github.com/pavley-mousa)
