# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![my solution screenshot](image.png)

### Links

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup
- BEM (Block Element Modifier) methodology
- CSS custom properties
- Flexbox
- CSS `clamp()` for fluid responsive design
- Google Fonts (Inter)
- Mobile-first workflow

### What I learned

During this project, I learned how to create fully responsive layouts without using media queries. The key technique was using CSS `clamp()` function combined with viewport units and the `min()` function.

```css
.profile-card {
  padding: clamp(1.5rem, 5vw, 2.5rem);
  width: min(100%, 384px);
}

.profile-card__avatar {
  width: clamp(80px, 20vw, 100px);
  height: clamp(80px, 20vw, 100px);
}
```

I also gained a deeper understanding of BEM methodology and how it helps create maintainable, scalable CSS. The naming convention makes it easy to understand the relationship between components.

```html
<main class="profile-card">
  <img class="profile-card__avatar" />
  <h1 class="profile-card__name">Jessica Randall</h1>
  <p class="profile-card__location">London, United Kingdom</p>
</main>
```

### Continued development

In future projects, I want to continue exploring:

- Advanced CSS functions like `clamp()`, `min()`, `max()`, and `calc()`
- CSS Grid for more complex layouts
- CSS custom properties (variables) for better theme management
- Accessibility best practices (ARIA labels, keyboard navigation)
- Performance optimization techniques


**What worked well:**
- Quick iterations and immediate feedback on code structure
- Learning new CSS techniques (clamp, min functions) with practical examples
- Understanding BEM methodology through concrete implementation

**What I learned:**
- How to ask specific technical questions to get better results
- The importance of validating AI-generated code
- Combining AI assistance with my own problem-solving skills

## Author

- Website - [Vincent Ochieng](https://www.your-site.com)
- Frontend Mentor - [@VIN9CENT](https://www.frontendmentor.io/profile/VIN9CENT)
- LinkedIn - [Vincent Ochieng](https://www.linkedin.com/in/vincent-ochieng-406076257/)
- GitHub - [@VIN9CENT](https://github.com/VIN9CENT)