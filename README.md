# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
- [Author](#author)


## Overview

This challenge was based on learning responsiveness for web pages. The idea was to create the product preview card, making sure that the card adapted to screen size changes, allowing for better viewing in both large and small screens.

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover and focus states for interactive elements

### Screenshot

![](./src/images/Screenshot1.png)
![](./src/images/Screenshot2.png)

### Links

- Solution URL: [https://github.com/auntfunny/Product_Preview_Card](https://github.com/auntfunny/Product_Preview_Card)
- Live Site URL: [https://product-preview-card-alpha-puce.vercel.app/](https://product-preview-card-alpha-puce.vercel.app/)

## My process

  I began by designing the mobile version of the app, using a grid as the main layout and a flexbox to form the card layout. I created all the HTML elements first and then started to design the card. After finishing with the mobile design, I moved to the desktop version and changed the layouts to better fit the screen size.

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow
- Tailwind CSS

### What I learned

I used a grid layout to center the card and format its size. I have used a flexbox to do this in the past, and after using the grid version, I decided that I prefer to use the Flexbox version when it is as simple as one item, because the Tailwind code grew very large because of all the different grid classes I had to add just to center and size one element.

```html
   <body class="grid grid-cols-[5%_90%_5%] md:grid-cols-[auto_600px_auto] grid-rows-[7%_86%_7%] md:grid-rows-[auto_450px_auto] md:h-screen text-sm bg-acccream">
    <main class="col-start-2 col-end-3 row-start-2 row-end-3 flex flex-col md:flex-row h-full">

```


### Continued development

  I want to continue my development with responsive grid designs, and try to make them more simply than the code I used this time. I want to try with more complicated designs to make the grids use more sections than just the center one.

## Author

- Website - [Anthony Black](https://anthonyblack.vercel.app/)
- Frontend Mentor - [@auntfunny](https://www.frontendmentor.io/profile/auntfunny)
- GitHub - [@auntfunny](https://github.com/auntfunny)

