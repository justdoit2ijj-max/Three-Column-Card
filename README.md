# Frontend Mentor - 3-column preview card component solution

This is a solution to the [3-column preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/3column-preview-card-component-pH92eAR2-). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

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
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover states for interactive elements

### Screenshot

![Design preview](./design/desktop-design.jpg)

### Links

- Solution URL: Not added yet
- Live Site URL: Not added yet

## My process

### Built with

- Semantic HTML5 markup
- Tailwind CSS
- CSS custom properties
- CSS Grid
- Mobile-first workflow
- Vite
- Google Fonts

### What I learned

This project helped me practice building a responsive card layout with Tailwind utility classes and custom theme fonts.

I used Google Fonts in one import to load both required font families and weights:

```css
@import url("https://fonts.googleapis.com/css2?family=Big+Shoulders:wght@700&family=Lexend+Deca:wght@400&display=swap");
```

I also added the font families to the Tailwind theme so they can be used directly in the HTML:

```css
@theme {
  --font-lexend-deca: "Lexend Deca", sans-serif;
  --font-big-shoulders: "Big Shoulders", sans-serif;
}
```

### Continued development

I want to keep improving my responsive layout skills, especially making small components look polished across both mobile and desktop screen sizes. I also want to continue practicing hover and focus states for better accessibility.

### Useful resources

- [Tailwind CSS documentation](https://tailwindcss.com/docs) - Helped with utility classes and custom styling.
- [Google Fonts](https://fonts.google.com/) - Used to load the required `Lexend Deca` and `Big Shoulders` fonts.
- [Frontend Mentor](https://www.frontendmentor.io/) - Provided the challenge brief and design assets.

### AI Collaboration

I used ChatGPT/Codex to help generate the correct Google Fonts import link and prepare this README based on the provided template.

## Author

- Frontend Mentor - Add your profile link here
