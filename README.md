# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). The goal was to recreate the provided product card design while keeping the layout responsive and accessible.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover and focus states for interactive elements

### Screenshot

![Desktop view](./images/screenshots/desktopView.png)

Additional states:

- ![Mobile view](./images/screenshots/mobileView.png)
- ![Hover/focus state](./images/screenshots/activeState.png)

### Links

- Solution URL: [https://github.com/kayode96-max/projectDescription](https://github.com/kayode96-max/projectDescription)
- Live Site URL: [https://project-description.vercel.app/](https://project-description.vercel.app/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox for layout and alignment
- Mobile-first workflow with a single breakpoint for the desktop layout

### What I learned

- Using a mobile-first approach kept the CSS small and made it easy to layer on the wider layout with a single media query.
- Leveraging `clamp()` on font sizes creates fluid typography that respects the design on both mobile and desktop.
- Adding focus-visible styles that match hover states improves accessibility without extra markup.

```css
.product-title {
  font-size: clamp(1.8rem, 2vw + 1rem, 2.4rem);
  line-height: 1.1;
}

.cta-button:focus-visible {
  outline: 2px solid hsl(158, 36%, 37%);
  outline-offset: 3px;
}
```

### Continued development

- Experiment with CSS Grid to compare against the current flex layout for even simpler alignment.
- Add light/dark theme toggles using CSS custom properties.
- Automate asset optimization and include a more formal Lighthouse checklist in future small components.

### Useful resources

- [MDN: Flexbox guide](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout/Basic_Concepts_of_Flexbox) – quick refresher for centering and gap handling.
- [MDN: clamp()](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp) – helped set fluid typography that stays within the design bounds.

## Author

- Website - [Usman Abdullahi](https://www.abdullahiusman.tech/)
- Frontend Mentor - [@kayode96-max](https://www.frontendmentor.io/profile/kayode96-max)
- GitHub - [@kayode96-max](https://github.com/kayode96-max)

## Acknowledgments

- Thanks to Frontend Mentor for the challenge brief and assets.
