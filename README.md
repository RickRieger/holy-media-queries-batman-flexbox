# Holy Media Queries, Batman! (Flexbox)

### 🔗 Live site: **[rickrieger.github.io/holy-media-queries-batman-flexbox](https://rickrieger.github.io/holy-media-queries-batman-flexbox/)**

A **responsive layout** exercise from the **Code Immersives** bootcamp in New York City (**March 2021**). It was forked from the instructor's repo. The starter was a desktop "holy grail" layout: header, then nav / articles / ads side by side, then footer. My job was to add **media queries** in [`style.css`](style.css) so it rearranges itself for tablets and phones, matching the instructor's screenshots in [`assets/`](assets). Resize the browser window on the live site to watch it switch. The instructor's original instructions are kept unchanged under [Original assignment](#original-assignment-from-the-instructor) below.

| Window width | Layout |
| --- | --- |
| **1100px and up** (desktop) | nav, articles and ads side by side (20% / 60% / 20%) |
| **700–1099px** (tablet) | nav becomes a bar under the header; articles and ads share the row below |
| **under 700px** (mobile) | everything in one column |

## What it practices

A **media query** is a block of CSS that applies only when its condition is true, here when the window is narrower than a given width:

```css
@media (max-width: 1099px) {     /* tablet AND mobile */
  #middle {
    flex-direction: column;      /* nav goes above articles + ads instead of beside them */
  }
}

@media (max-width: 699px) {      /* mobile only: comes later, so it wins */
  #main {
    flex-direction: column;      /* articles above ads too */
  }
}
```

Two ideas carry the whole exercise:

- **Flexbox's `flex-direction` does most of the work.** The same HTML becomes a row or a column just by flipping `row` and `column`, so there's no need to move anything in the HTML.
- **Later rules override earlier ones.** Every query below 1100px gets the tablet changes. The mobile query comes after them and only overrides what's different on a phone, so nothing is written twice.

## Run it

It's a static page, so there's nothing to install: open `index.html` in a browser and resize the window. It's published with **GitHub Pages** from the `master` branch.

## Cleanup log

### 2026-12-02

My "finished" and "changed css" commits built both layouts, and they looked like the screenshots. The breakpoints didn't match the assignment, though, and the instructor's desktop layout had a small scrolling problem.

**1. The breakpoints were off**

*Why:* the assignment asks for the mobile layout below **700px** and the tablet layout from there up to below **1100px**. My queries used 600px and 1200px. So a 650px-wide phone got the tablet layout, and a 1150px laptop got the tablet layout instead of the desktop one.

```css
@media (max-width: 599px) { ... }                         /* before */
@media (max-width: 1200px) and (min-width: 600px) { ... }

@media (max-width: 1099px) { ... }                        /* after */
@media (max-width: 699px) { ... }
```

**2. The desktop layout scrolled sideways**

*Why:* the starter made each row `100vw` wide. But `100vw` includes the scrollbar, and the page also had the browser's default 8px margin, so the layout was 16px too wide **and** too tall, and scrolled a little both ways. The rows are now `100%` wide, the page margin is 0, and the articles and ads are sized as 75% / 25% of their row. That's still 60% / 20% of the page: at 1400px the columns are the same 280 / 840 / 280 pixels, with no scrolling.

**3. Tidied the media queries**

*Why:* both queries repeated `width: 100%` for every section, the indentation was uneven, and the mobile query gave articles and ads heights of 70% and 40%, which adds up to 110%. It worked only because flexbox quietly shrank them. Now the tablet rules apply to everything below 1100px, and the mobile query only overrides what changes, using flex shares (`flex: 7` and `flex: 4`) for the articles and ads.

To check that nothing moved, I measured every section's position and size at 375, 650, 700, 900 and 1099 pixels wide, before and after: **identical to the pixel**.

**4. Updated the live site and added this README**

*Why:* the page was already on GitHub Pages, so the live site now shows these changes. The stylesheet link has a version tag (`?v=2026-12-02`), so returning visitors don't get the old CSS from their browser's cache. I also removed the `.vscode` folder, which only held my editor's settings.

---

## Original assignment (from the instructor)

### Holy Media Queries, Batman! - Flexbox

### Introduction

Now we'll be using CSS Flexbox to change a holy grail layout into a _responsive_ holy grail layout. You should be able to complete this using ONLY the CSS file, but... use whatever tools you like. As long as one of those tools is media queries! 


### Scared By Flexbox?

You shouldn't be! You are, after all, a little more familiar with it. But if you'd rather, you can always switch to [the Grid version of this challenge](https://github.com/ci-wdi-900/holy-media-queries-batman-grid).


### Setup

This is a fork-and-clone situation. Go do that thing!


### Basics

You have as resources:

1. A holy grail layout. Your desktop layout is done!
2. Screenshots in `assets` for a tablet layout and a mobile layout. Check them out!


### Your Goal

It doesn't have to be _pixel-perfect_, but implement the following two layouts:

1. A mobile layout that takes effect if the screen is below 700 pixes wide.
2. A tablet layout that takes effect if the screen is bigger than the mobile layout but below 1100 pixels wide.

Remember: The goal here is to practice your media queries and Flexbox, **NOT** to work on your pixel-perfect heights and widths!


### Good Luck!

But Batman doesn't need _luck_.
