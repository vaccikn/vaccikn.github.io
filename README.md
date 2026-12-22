# Andrew Zhang’s personal site

The site lives in `index.html`. To preview an edit on your computer, download that file and open it in your browser. You can edit it in a plain-text editor or directly on GitHub.

## Edit an existing page

1. Open `index.html` on GitHub and click the pencil icon.
2. Search for the ID you want, such as `id="research"` or `id="about"`. The title is in the `<h1>`, the subtitle is in the paragraph with `class="subtitle"`, and the About me copy is in the paragraph with `class="about-copy"`.
3. Click **Commit changes** to save. Once GitHub Pages finishes deploying, refresh your site to see the edit. Check the **Actions** tab for deployment progress.

To update the email, search for `mailto:` and edit both the address inside the link and the text visitors see.

## Replace a bookmark’s placeholder items

Paste this block inside the section you want to edit, just before its closing `</section>`. Each `<li>` is one row, in the order it will appear. Use short titles so they fit in the bookmark.

```html
<template class="bookmark-entries">
  <li>What I’m working on</li>
  <li><a href="files/reading-notes.pdf">Reading notes</a></li>
  <li><a href="https://example.com/">A related link</a></li>
</template>
```

If you use the PDF example, add your PDF at `files/reading-notes.pdf` in the repository or change the link to match its actual path. Scroll past the last row to stretch the bookmark. Keep pulling to loop back to the first row. Sections without custom entries use their `data-item` value to generate placeholders.

## Add a page

1. In `index.html`, paste this section before the closing `</main>`.

   ```html
   <section class="page" id="reading" aria-labelledby="reading-title" hidden>
     <div class="intro">
       <h1 class="page-title" id="reading-title" tabindex="-1">Reading</h1>
       <p class="subtitle">Books and notes</p>
       <p class="byline">Andrew Zhang</p>
     </div>
     <template class="bookmark-entries">
       <li>Books to read</li>
       <li>Reading notes</li>
     </template>
   </section>
   ```

2. Find the home bookmark by searching for `id="home-bookmark"`. Add this line inside its `<ul>` with the other links.

   ```html
   <li><a href="#reading">Reading</a></li>
   ```

3. Commit the edit and open `/#reading` on your site after deployment. For another page, choose a new short ID and use it in the section ID, heading ID, and home link.

To give the page its own colors, put a rule beside the existing `.portfolio[data-page="research"]` rule in the style block. The first color is used for the bookmark and the link strip. The second is used for the A.T.Z. initials.

```css
.portfolio[data-page="reading"] {
  --accent: #ffbd59;
  --mark: #fff3e3;
}
```
