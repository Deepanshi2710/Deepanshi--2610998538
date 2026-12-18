# HTML Practical File

**Student Name:** Deepanshi
**Roll Number:** 2610998538
**University:** Chitkara University

A static website containing the HTML practical file. The homepage (`index.html`) lists all 8 practicals as clickable links.

## Practicals

| No. | Practical | Lab Plan | Opens |
|-----|-----------|----------|-------|
| 1 | Client-Server Architecture and HTTP Requests and Responses using Browser Developer Tools | Labs 1-2 | `practical1.pdf` |
| 2 | Basic Blog Webpage using Semantic HTML | Labs 3-6 | `practical2.html` |
| 3 | Contact Form, Product Listing Table, Favicon and Meta Tags | Labs 7-10 | `practical3.html` |
| 4 | Internal and External CSS, Selectors and Specificity | Labs 11-12 | `practical4.html` |
| 5 | CSS Text Formatting, Box Model and Units | Labs 13-16 | `practical5.html` |
| 6 | Responsive Navigation Bar using Flexbox and Media Queries | Labs 17-20 | `practical6.html` |
| 7 | CSS Pseudo-classes, Pseudo-elements and Animation | Labs 21-26 | `practical7.html` |
| 8 | Bootstrap Grid System, Utility Classes and Static Website Deployment on GitHub Pages | Labs 27-30 | `practical8.html` |

Each of the pages `practical2.html` to `practical8.html` shows the practical question, the complete syntax-highlighted source code (with a **Copy code** button), a live output preview, and a **Back to Home** link.

## Folder Structure

```
html-practical-file/
|-- index.html              Homepage (index of all practicals)
|-- practical1.pdf          Practical 1 - theory (PDF)
|-- practical2.html ... practical8.html   Code + output pages
|-- README.md
|-- .nojekyll               Tells GitHub Pages to serve the files as they are
|-- assets/                 logo.svg (college logo placeholder), favicon.svg
|-- css/                    style.css, github-dark.min.css (code theme)
|-- js/                     main.js, highlight.min.js (syntax highlighting)
`-- demos/                  The runnable programs of each practical
    |-- practical2/         index.html, about.html, images/blog-banner.svg
    |-- practical3/         index.html, favicon.svg
    |-- practical4/         index.html, style.css, images/blog-banner.svg
    |-- practical5/         index.html
    |-- practical6/         index.html
    |-- practical7/         index.html
    `-- practical8/         index.html
```

The code shown on every practical page is exactly the code of the matching folder in `demos/`. Each folder can be copied anywhere and opened on its own by double-clicking its `index.html`.

## How to Open the Project on Your Computer

1. Extract the ZIP file.
2. Double-click `index.html` to open the homepage in any web browser.
3. Click a practical to open it.

No installation or server is required. Practical 8 loads Bootstrap from the internet (CDN), so an internet connection is needed for its output to be styled.

## Adding the College Logo

The homepage uses `assets/logo.svg` as a placeholder. To use the real logo, save it in the `assets` folder (for example `assets/logo.png`) and change this line in `index.html`:

```html
<img class="logo" src="assets/logo.svg" alt="College logo">
```

to

```html
<img class="logo" src="assets/logo.png" alt="College logo">
```

## Uploading to GitHub and Publishing with GitHub Pages

1. Create a new **public** repository on GitHub (for example `html-practical-file`).
2. Upload the **contents** of this folder so that `index.html` is in the root of the repository (drag and drop on the GitHub page, or use Git):
   ```
   git init
   git add .
   git commit -m "HTML practical file"
   git branch -M main
   git remote add origin https://github.com/<your-username>/html-practical-file.git
   git push -u origin main
   ```
3. Open the repository **Settings -> Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder, and click **Save**.
5. After one to two minutes the site is live at:
   `https://<your-username>.github.io/html-practical-file/`

The homepage `index.html` loads by default. All links use relative paths, so they work both locally and on GitHub Pages.
