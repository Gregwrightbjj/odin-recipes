# Project 01 · Odin Recipes

I built Odin Recipes for [Project: Recipes](https://www.theodinproject.com/lessons/foundations-recipes), the first project in the HTML Foundations section of The Odin Project’s Foundations course. The goal was to use HTML to build a small website that visitors can navigate from page to page.

[View the live site](https://gregwrightbjj.github.io/odin-recipes/)

## Visual walkthrough

![Odin Recipes homepage showing links for Lasagna, Fried Chicken, and Veggie Pizza](docs/screenshots/recipes-browser.png)

**How to read it.** Pick one of the links to open its recipe. Use **Home** on the recipe page to return to this screen.

Click **Lasagna**, look for the ingredients and steps, then use **Home** to return. [Open the project walkthrough](https://github.com/Gregwrightbjj/Full_Stack/blob/main/PROJECT_CHEAT_SHEETS/odin-recipes.md)

## What I built

The homepage links to three recipes: lasagna, fried chicken, and veggie pizza. Each recipe page includes a photo of the finished dish, a short description, an ingredient list, numbered cooking instructions, and a **Back to Home** link.

## How the files fit together

Follow the Lasagna link. The homepage starts at the project root and goes into `recipes/`. The Lasagna page then starts inside `recipes/`, so its image must go up one directory before looking inside `images/`. Open Lasagna and click **Back to Home** to check both directions.

| Starting page | Path the browser reads | Where it lands |
| --- | --- | --- |
| Homepage | `recipes/lasagna.html` | Lasagna recipe |
| Lasagna | `../images/lasagna.jpg` | Photo of the dish |
| Lasagna | `../index.html` | Homepage |


```text
odin-recipes/
├── README.md
├── index.html
├── style.css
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

**What you just did.** You made a round trip with two file paths. **Lasagna** opens a page inside `recipes/`. **Home** on that page takes the browser up one folder to `index.html`, so a visitor can get back without using the browser’s Back button.

**Why Odin starts with plain HTML.** First make the homepage and the three recipe pages work with HTML. Click Lasagna, then return Home. If that works before the stylesheet is linked, you’ve checked that the files and links work on their own. The stylesheet later changes how they look. Odin also suggests trying the build yourself before opening finished student solutions, so you get to make the choices about headings, paths, and file order.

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

Clone or download this repository. From the project folder in Ubuntu WSL, run:

```bash
# Open the homepage in Windows. Expect the Odin Recipes heading and links
# to lasagna, fried chicken, and veggie pizza.
explorer.exe "$(wslpath -w "$PWD/index.html")"
```

**What these commands do.** WSL translates the HTML file’s path. Windows opens the file in the associated browser.

Open **Lasagna**, check that its photo and numbered steps appear, then select **Back to Home**. If you get a file-not-found error, recheck the relative path from the file containing the link. The table above shows which links go into a subfolder and which use `../` to go up one folder.

**Follow one example.** Click **Lasagna** and read the new address. The browser starts at the homepage and goes one folder down to `recipes/lasagna.html`. When you click **Back to Home**, the starting point is now inside `recipes/`. The `../` in `../index.html` goes up one folder before opening the homepage.

## If you get stuck

| What you see | What it means | What to check first |
| --- | --- | --- |
| **Lasagna** opens a missing page. | The browser could not find the recipe at the link's address. | From the homepage, check that the link points to `recipes/lasagna.html` and the file uses that exact spelling. |
| The recipe opens, but **Home** fails. | The browser may be looking for the homepage inside `recipes/`. | On the recipe page, check for `../index.html`. The `../` goes up one folder before opening the file. |

**How to read it.** Follow one link each way. The homepage and recipe page start in different folders, so their paths start from different places.

## Shared stylesheet

The homepage loads `style.css` from its own folder. Each recipe page uses `../style.css` to go up one folder and load that same file. Edit the shared stylesheet and reload the homepage and a recipe page to see the new style in both places.

## What you just did

You connected the homepage and recipe pages in both directions, then gave the pages one shared stylesheet. Clicking **Lasagna → Back to Home** proves each link starts in the right folder. The ingredients use bullets and the cooking steps use numbers, so the reader can tell what to gather and what to do first.
