# gardencode (Gardens of Distinction)

Responsive web application for professional garden design, grounds planning, and outdoor maintenance services.

## Tech Stack

- Markup: Semantic HTML5
- Styling: Modern CSS3 (CSS Grid, Flexbox, Custom Properties)
- Scripting: Vanilla JavaScript (ES6+)

## Getting Started

### Prerequisites

- Any modern web browser (Chrome, Firefox, Safari, Edge)

### Execution

1. Open `index.html` directly in your web browser.
2. Alternatively, run a local web server:
   ```bash
   npx serve .
   ```
   Or using Python:
   ```bash
   python -m http.server 8000
   ```

## Architecture

![Architecture Overview](architecture.svg)

The project employs a lightweight static front-end architecture. Structural content is defined cleanly in HTML5 semantic elements, styled with responsive CSS grid and flexbox containers that adapt to mobile, tablet, and desktop viewports without external framework dependencies. Vanilla JavaScript handles client-side interactivity, navigation toggles, smooth scrolling behavior, and quote calculator events.
