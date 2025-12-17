# My Business Website Project - Manu's Restaurant

## About This Project
This is a website I built for **Manu's Restaurant**. It includes **4** pages and has **responsive design, semantic HTML5 structure, CSS Grid & Flexbox layouts, and interactive JavaScript features**.

## What I Learned
- **HTML5 Structure**: I learned how to use semantic tags properly (header, nav, main, section, footer).
- **CSS Layouts**: I mastered CSS Grid and Flexbox for different layouts (hero section, menu grid).
- **SASS Organization**: I learned to organize CSS with variables (using CSS Custom Properties) and structured files.
- **JavaScript**: I added interactive features like **mobile menu toggle, smooth scrolling, and intersection observers**.
- **Accessibility**: I made sure the website works for everyone using ARIA labels and keyboard navigation support.

## Challenges & Solutions
- **Challenge 1**: Making the layout responsive
  - *Solution*: Used CSS Grid with media queries to adapt the layout from mobile to desktop screens.
- **Challenge 2**: Implementing an accessible mobile menu
  - *Solution*: Used JavaScript to toggle classes for visibility and updated `aria-expanded` attributes for screen readers.

## How to View This Website
1. Download the project files.
2. Open `index.html` in your browser.
3. Or visit the live URL (if deployed).

## Screenshots
*(Include screenshots of your website on desktop and mobile here)*

---

# Quality Standards Checklist

## Project Overview
**Manu's Restaurant** is a multi-page business website designed to showcase the restaurant's menu, provide information about the business, and allow customers to get in touch. The goal was to build a fully responsive, accessible, and performant website using modern web technologies.

## Setup Instructions
1. **Clone/Download**: Download the project folder `business-website` to your local machine.
2. **Open**: Navigate to the folder and open `index.html` in any modern web browser (Chrome, Firefox, Edge, Safari).
3. **Explore**: Use the navigation menu to browse Home, About, Menu, and Contact pages.

## Code Structure
The project follows a clear file hierarchy:

```
business-website/
├── css/
│   ├── main.css        # Base styles and variables
│   ├── layout.css      # Grid and Flexbox layouts
│   └── responsive.css  # Media queries for responsiveness
├── js/
│   └── main.js         # Interactive logic (Menu, Scroll, Lazy load)
├── index.html          # Home page
├── about.html          # About page
├── services.html       # Menu/Services page
├── contact.html        # Contact page
└── README.md           # Project documentation
```

## Visual Documentation
*(Placeholders for screenshots)*
- **Desktop View**: Shows the full navigation bar and grid layouts.
- **Mobile View**: Shows the hamburger menu and stacked layouts.

## Technical Details
- **HTML5**: Uses semantic elements like `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, and `<footer>` for better SEO and accessibility.
- **CSS Architecture**:
  - **Variables**: Defined in `:root` (e.g., `--primary-color`, `--font-family`) for consistent theming.
  - **Flexbox**: Used for the navigation bar, footer, and alignment of hero content.
  - **CSS Grid**: Used for the "Featured Dishes" and "Menu Categories" sections to create responsive card layouts (`repeat(auto-fit, minmax(...))`).
- **JavaScript**:
  - **Event Delegation**: Efficient handling of navigation clicks.
  - **Intersection Observer API**: Used for lazy loading images to improve performance.
  - **DOM Manipulation**: Toggling `.active` classes for the mobile menu.
- **Frameworks**: Bootstrap 5 CDN is included for additional utility support.

## Testing Evidence
- **Browser Testing**: Verified functionality on Chrome, Firefox, and Edge.
- **Responsiveness**: Tested on multiple viewport sizes:
  - Mobile (< 768px): Stacked layout, hamburger menu.
  - Tablet (768px - 1024px): Adaptive grids.
  - Desktop (> 1024px): Full multi-column layouts.
- **Accessibility**:
  - Validated keyboard navigation (Tab key focus).
  - Checked color contrast ratios.
  - Ensured all images have `alt` text.
  - Verified ARIA attributes for dynamic elements.

## Component Architecture
### Site Structure
```mermaid
graph TD
    Home[Home Page] --> About[About Us]
    Home --> Menu[Menu / Services]
    Home --> Contact[Contact Us]
    
    Menu --> Dishes[Featured Dishes]
    Menu --> Categories[Categories]
    
    Contact --> Form[Contact Form]
    Contact --> Info[Location Info]
```

### Data Flow & Component Hierarchy
```mermaid
graph TD
    subgraph Frontend
        HTML[HTML Structure] --> CSS[CSS Styling]
        HTML --> JS[JavaScript Interactivity]
        
        CSS --> Layout[Layout (Grid/Flex)]
        CSS --> Resp[Responsiveness]
        
        JS --> Nav[Mobile Menu Toggle]
        JS --> Scroll[Smooth Scroll]
        JS --> Lazy[Lazy Loading]
    end
    
    subgraph Components
        Header[Header / Nav]
        Hero[Hero Section]
        Cards[Content Cards]
        Footer[Footer]
    end
    
    Header --> HTML
    Hero --> HTML
    Cards --> HTML
    Footer --> HTML
```
