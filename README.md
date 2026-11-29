# Odin Recipes

I built Odin Recipes for [Project: Recipes](https://www.theodinproject.com/lessons/foundations-recipes), the first project in the HTML Foundations section of The Odin Project’s Foundations course. The goal was to use HTML to build a small website that visitors can navigate from page to page.

[View the live site](https://gregwrightbjj.github.io/odin-recipes/)

## What I built

The homepage links to three recipes: lasagna, fried chicken, and veggie pizza. Each recipe page includes a photo of the finished dish, a short description, an ingredient list, numbered cooking instructions, and a **Back to Home** link.

## How the files fit together

```text
odin-recipes/
├── README.md
├── index.html
├── images/
│   ├── lasagna.jpg
│   ├── fried-chicken-5.jpg
│   └── Veggie-Pizza-12.jpg
└── recipes/
    ├── lasagna.html
    ├── fried-chicken.html
    └── veggie-pizza.html
```

The homepage uses a relative path like `recipes/lasagna.html` to reach a recipe. From inside `recipes/`, the Home link uses `../index.html` to go up one folder and return to the homepage. The recipe images use the same `../` pattern to reach the `images/` folder.

## What I practiced

- Writing the HTML boilerplate for each page and organizing content with headings and paragraphs.
- Using relative links to connect pages in different folders.
- Adding images with alternative text that describes the dish.
- Using an unordered list for ingredients and an ordered list for instructions, where the sequence matters.
- Staging and committing my project files with Git, then pushing the `main` branch to GitHub.

## How I published it

I used GitHub Pages to publish the site from the root of the `main` branch. During setup, the Pages branch selector was empty. I learned that GitHub Pages can only select a branch that already exists on GitHub, so I had to make my first local commit and push `main` before I could select it.

After deployment, I opened the live homepage, checked that all three recipe pages loaded, and verified that each **Back to Home** link pointed to the homepage.

## Open it locally

Clone or download this repository, then open `index.html` in your browser. The project uses plain HTML, so you can open the file directly.

## What comes next

This version focuses on HTML structure and navigation. I’ll revisit the project in a later Odin lesson to style it with CSS.