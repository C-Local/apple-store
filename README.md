# Apple Store

A product landing page for a fictional piece of fruit, presented in the style of a premium technology launch. It is built with HTML and CSS only, including the video popup and basket dropdown.

This project was completed as guided coursework in Front End Now (FEN), taught by Harry Ashton. The project concept and direction came from the course, with modification on my part. This repository is a record of the fundamentals I practiced, not an original product design.

> This is a parody made for practice. It is not affiliated with or endorsed by Apple Inc., and nothing is for sale.

## Overview

- **Header:** a logo, navigation links, a search icon, and a cart icon with a basket dropdown
- **Hero:** a product image with a title, description, price, and call-to-action buttons
- **Video popup:** an embedded YouTube video that opens over the page
- **Specs:** four headline product claims
- **Footer:** breadcrumbs, six columns of links, and legal text

This is a front-end layout exercise. The basket contents are fixed, and the search icon, order button, and most links are placeholders.

## Built with

- HTML5
- CSS3 (Flexbox, media queries, gradients, transitions, and keyframe animations)
- [Font Awesome 7.0.1](https://fontawesome.com/) for icons, loaded from a CDN
- [Open Sans](https://fonts.google.com/specimen/Open+Sans), loaded from Google Fonts

There is no JavaScript, framework, or build step.

## Project structure

```
apple-store-ui-project/
├── .vscode/       # Editor settings
├── images/        # Logo and product images
├── index.html     # Page content and structure
└── styles.css     # All styles for the page
```

## Getting started

1. Clone or download this repository.
2. Open the project folder in a code editor.
3. Start a local web server from that folder, such as the Live Server extension for Visual Studio Code.

A local server is recommended because some image paths start from the site root, so those images will not load if `index.html` is opened directly. An internet connection is needed for the icons, font, and video.

## How it works

### HTML

`index.html` is divided into a header, hero section, specs section, video popup, and footer. Repeated items, such as the specs and footer columns, share the same markup pattern so that one set of styles covers each group.

### CSS

- **Naming:** Many classes follow a BEM-inspired pattern, such as `hero__title` and `footer__column`, which shows the component each style belongs to.
- **Responsive layout:** Most sections start as a single column. Media queries with `min-width` then add horizontal layouts as the screen gets wider.
- **Layered hero:** At 1200px and above, the product image is positioned behind the text to create an overlapping effect.
- **Staggered entrance:** The hero, specs, and footer content fade in with increasing delays, which guides the eye down the page.

### Popups without JavaScript

The video popup and basket dropdown use the CSS `:target` selector:

1. Each popup is hidden and has an `id`, such as `videoModal`.
2. A link to `#videoModal` adds that `id` to the page address.
3. The selector `.modal:target` matches the element named in the address and displays it.
4. The close link points to `#`, which clears the target and hides the popup.

The basket dropdown also opens on hover.

This shows how CSS can respond to the page address. The tradeoff is limited control: CSS cannot stop the video when the popup closes or manage keyboard focus. JavaScript with the HTML `dialog` element would handle both better.

## What I practiced

- Building a multi-section landing page
- Creating layouts that adapt across several screen sizes
- Layering content with positioning and `z-index`
- Using `:target` and `:hover` to show and hide content
- Adding gradients, transitions, and staggered animations

## Possible improvements

- Stop the video when the popup closes
- Improve keyboard and screen reader support for the popups and icon links
- Refine the header, hero, and video sizing for small phones
- Make the basket functional with JavaScript
- Connect the placeholder links to real sections or pages
