# Alura Books

A responsive bookstore page created with HTML and CSS as part of Alura's studies. The project showcases new releases, best-selling books, categories, email signup, and links to platform partners.

## Preview

Open the `index.html` file in a browser to view the project.

## Responsiveness

The interface was developed with adaptive layouts for three main screen sizes:

- **Mobile:** Hamburger menu, single-column content, and compact cards.
- **Tablet and desktop:** Horizontal navigation, carousel navigation arrows, and a card beside the slides.
- **Large screens:** Expanded spacing, centered content, and optimized widths for the banner, contact section, and footer.

The main breakpoints used in the CSS files are:

| Breakpoint      | Behavior                                                       |
| --------------- | -------------------------------------------------------------- |
| Below `1024px`  | Mobile layout and side category menu                           |
| `1024px` and up | Desktop navigation, expanded carousel, and multi-column footer |
| `1728px` and up | Widescreen layout with larger spacing and distributed content  |

The carousel uses SwiperJS and displays three slides at a time. The rest of the page combines Flexbox, fluid widths, wrapping, and media queries to adapt to different screen sizes.

## Features

- Adaptive category menu
- Banner with search field
- Two book carousels
- Recommendation cards and featured author
- Responsive topic list
- Email signup form
- Footer organized into categories on larger screens

## Technologies

- HTML5
- CSS3
- Google Fonts

## Structure

```text
alura-books/
├── index.html
├── Images/
└── styles/
    ├── styles.css
    ├── reset.css
    ├── header.css
    ├── banner.css
    ├── carousel.css
    ├── topics.css
    ├── contact.css
    └── footer.css
```

## How to run

1. Clone or download this repository.
2. Open the `alura-books` folder.
3. Open `index.html` in your browser.

You can also run it with the Live Server extension for VS Code.
