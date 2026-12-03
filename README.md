# web-development-assignment2
# My Portfolio Website

A responsive personal portfolio website built using **HTML5** and **CSS3**. This project is part of the **CSE103 Lab (LAB 3)** at K.R. Mangalam University. It extends the Lab 2 project by adding professional CSS styling: a colour theme, Google Fonts, a styled navigation bar, the box model, a styled skills table, custom buttons, fixed positioning, and responsive design.

## Table of Contents

 [Project Overview](#project-overview)
 [Objectives](#objectives)
 [Features](#features)
 [Page Sections](#page-sections)
 [Technologies Used](#technologies-used)
 [Project Structure](#project-structure)
 [CSS Concepts Implemented](#css-concepts-implemented)
 [Design Details](#design-details)
 [Responsive Design](#responsive-design)
 [Customization Guide](#customization-guide)
 [Learning Outcomes](#learning-outcomes)
 [Author](#author)

## Project Overview

This portfolio website presents a student developer's introduction, skills, projects and contact details in one clean, easy-to-navigate page. The focus of this lab is **styling with CSS**: applying a consistent colour theme and typography, structuring content with the box model, and making the page responsive on all devices.

## Objectives

- Built on the Lab 2 HTML structure and enhance it with modern CSS
- Applied a consistent colour theme (2-3 colours) and a Google Font
- Styled the navigation bar with hover effects
- Used margins, padding, borders and shadows to space and separate sections
- Style a skills table for readability
- Customized buttons with hover effects
- Used `position: fixed` for a sticky navbar and a "Back to Top" button
- Write clean, consistent and well-commented CSS
- Make the website look good on desktop, tablet and mobile

## Features

- Sticky (fixed) navigation bar with smooth hover effects
- Hero section with the heading "Hi, I am Full Stack Developer" and a profile picture
- About Me section with a circular profile image and introduction
- Skills section with a styled table (header colour, borders, alternating row colours)
- Projects section with card-style project boxes
- Contact form with Name, Email and Message fields and a styled Send button
- Footer with copyright information
- Floating "Back to Top" button fixed at the bottom-right corner
- Horizontal rules (`<hr>`) and box shadows to separate sections visually
- Fully responsive layout using Flexbox, Grid and media queries

## Page Sections

| Section | Description |
|---------|-------------|
| **Header / Navbar** | Site title "My Portfolio" with links: About, Skills, Projects, Contact |
| **Hero** | Greeting, role title, short tagline and profile image |
| **About Me** | Short bio and the story of learning web development |
| **My Skills** | Table listing each skill and its level (HTML - Beginner, CSS - Beginner, JavaScript - Learning) |
| **My Projects** | Cards for Project 1 (a simple HTML and CSS webpage) and Project 2 (another mini project) |
| **Contact Me** | Form with name, email, message and a Send button |
| **Footer** | Copyright notice |
| **Back to Top** | Fixed button to scroll back to the top of the page |

## Technologies Used

| Technology | Purpose |
|------------|---------|
| **HTML5** | Semantic structure of the page (`header`, `nav`, `section`, `table`, `form`, `footer`) |
| **CSS3** | Styling, layout, colours, fonts, responsiveness |
| **Google Fonts** | Professional typography (Poppins or Roboto) |
| **Git and GitHub** | Version control and project hosting |

## Project Structure

```
portfolio/
│
├── index.html        # Main HTML file with all sections
├── style.css         # All CSS styles (organized with comments)
├── images/           # Profile picture and screenshots
│   └── profile.png
└── README.md         # Project documentation
```

## CSS Concepts Implemented

### 1. Colour Theme and Fonts
- 2-3 consistent colours (HEX/RGB) used for background, text and headings
- A Google Font (Poppins/Roboto) imported with `@import` or a `<link>` tag

### 2. Navigation Styling
- `<nav>` with a background colour
- `<a>` links with padding, `text-decoration: none` and hover effects

### 3. Box Model (Spacing)
- `margin` and `padding` between About, Projects and Contact sections
- Borders and `box-shadow` to separate content neatly

### 4. Skills Table Styling
- Table borders and `border-collapse`
- Coloured header row
- Alternating row colours (`tr:nth-child(even)`)
- Padding inside cells for readability

### 5. Buttons
- Custom `background-color`, `padding` and `border-radius`
- `:hover` effects (colour change, transition)

### 6. Positioning
- `position: fixed` for the sticky navigation bar
- `position: fixed` for the "Back to Top" button (bottom-right)

### 7. Visual Elements
- `<hr>` with styled borders between sections
- `box-shadow` on images and cards for a polished look

### 8. Consistency and Clean Code
- Same fonts, spacing and colours across the page
- Comments for every block, for example `/* Navigation Styles */`

## Design Details

**Colour palette (example; update to match your CSS):**

| Use | Colour |
|-----|--------|
| Primary (navbar, buttons, table header) | `#0047AB` (blue) |
| Accent (hero role text) | `#FF5A36` (orange-red) |
| Background | `#F7F7F7` (light grey) |
| Text | `#222222` (dark grey) |

**Typography:** Poppins (Google Fonts), with sans-serif as the fallback.

**CSS code organization:**

```css
/* Global Styles */
/* Navigation Styles */
/* Hero Section */
/* About Section */
/* Skills Table */
/* Projects Section */
/* Contact Form */
/* Buttons */
/* Footer */
/* Back to Top Button */
/* Media Queries */
```

## Responsive Design

The website adapts to different screen sizes using **media queries** and **flexible CSS units** (`%`, `rem`, `vw`):

| Device | Behaviour |
|--------|-----------|
| **Desktop** | Full-width layout, navbar links in a row, hero text beside the image |
| **Tablet** | Reduced spacing, resized cards and images |
| **Mobile** | Single-column stacked layout, content fits the screen width |

Example:

```css
@media (max-width: 768px) {
  .hero { flex-direction: column; text-align: center; }
  nav a { display: block; }
}
```

## Customization Guide

- **Name and bio:** edit the text in the About Me and Hero sections of `index.html`
- **Profile image:** replace `images/profile.png` with your own photo
- **Colours:** change the HEX values in `style.css`
- **Skills:** add or remove rows in the skills `<table>`
- **Projects:** duplicate a project card and update the title and description
- **Fonts:** change the Google Fonts import and the `font-family` property

## Learning Outcomes

After completing this project, I learned how to:

- Structure a multi-section webpage with semantic HTML
- Apply colour themes and web fonts with CSS
- Style navigation bars, tables, forms and buttons
- Use the CSS box model (margin, padding, border) effectively
- Position elements with `position: fixed`
- Build responsive layouts with media queries
- Write clean, readable and well-commented CSS
- Use Git and GitHub to version and publish a project

## Author

**Dourish Swami**
B.Tech in Computer Science and Engineering
K.R. Mangalam University, Alwar, Rajasthan
GitHub: [@dourish7](https://github.com/dourish7)

