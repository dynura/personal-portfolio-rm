# Portfolio Website

This repository contains my completed solution to the [Portfolio Website Project](https://roadmap.sh/projects/portfolio-website) challenge on roadmap.sh.

## Project Overview
The objective of this project is to build a fully responsive, semantic multi-page portfolio website using **HTML5 and custom CSS**. This challenge serves to master CSS layout techniques (Flexbox), responsive web design media queries, and maintaining uniform layout alignment architectures across varying viewport dimensions without relying on external UI frameworks.

## Features & Requirements Met
- **Semantic Structure:** Unified separate page flows (`index.html`, `projects.html`, `articles.html`, `contact.html`) structured with semantic tags such as `<header>`, `<main>`, `<section>`, `<article>`, `<aside>`, and `<footer>`.
- **Custom Desktop Layout:** Implemented a clean, multi-column desktop layout using precise Flexbox alignment properties and structural borders.
- **Pixel-Perfect Mobile Responsiveness:** Designed a custom `@media (max-width: 768px)` system that centers header components and collapses grid contents cleanly into vertical layouts featuring full-bleed edge-to-edge section dividers.
- **Form Layout Mapping:** Configured an accessible, cleanly aligned input structure inside the contact section with responsive dimensions and custom field focus margins.
- **Layout Shift Protection:** Added native CSS scrollbar gutter settings to freeze page width containers and completely eliminate shifts when switching between long and short documents.

## Bonus Features Implemented
- **Google Fonts Typography:** Integrated the modern, high-legibility sans-serif typeface **Inter** via Google Fonts API layers to elevate readability.
- **Native Dark Mode Support:** Built a dynamic, framework-free color scheme inversion workflow utilizing responsive custom CSS properties (`:root` variables) tracked automatically against user browser system preferences (`prefers-color-scheme`).
- **Free Web Hosting Deployment:** Published the production builds live to production networks using free infrastructure automation tools.

## Setup & Preview
To preview this project locally, simply clone the repository and open `index.html` in any modern web browser.