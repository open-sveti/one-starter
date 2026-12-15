---
permalink: /
eleventyNavigation: { key: Home, order: 1 }
---

<h1>➀ Starter</h1>

<big>One of the [smallest](//buildawesome.one/starters/) and easiest to maintain starters for Build Awesome (11ty)
-- perfect for blogs, docs, landing pages, or anything content-driven.</big>

Powered by [Build Awesome ➀ne](//buildawesome.one/) and [Blades CSS](//blades.dev/).

![](https://trendshift.io/api/badge/trendshift/repositories/78215/daily?language=Nunjucks)

---

## Thin client <br><sub style>architecture</sub>

<article class="breakout-item-max" style="font-size: larger; border-top: none; background: none">
<article>

<i class="fa-solid fa-microchip"></i> At its core, **➀ne Starter** is powered by the [Build&nbsp;Awesome&nbsp;(11ty)](//build.awesome.me/) static site generator.

</article>
<div class="grid">
<article>

<i class="fa-solid fa-puzzle-piece"></i> JS helpers are distributed via the separate, unopinionated [➀ne&nbsp;Plugin](//buildawesome.one/plugin/), so they are independent from the Starter.

</article><article>

<i class="fa-solid fa-palette"></i> Base templates and CSS styles are provided by the separate, minimalist [Blades&nbsp;CSS](//blades.dev/) framework.

</article>
</div>
<footer style="display: flex; gap: 1rem">
<big style="font-size: 2em">📦</big>

Finally, a single reusable [➀ne&nbsp;Config](//buildawesome.one/config/) package bundles everything above with a [dozen](//github.com/open-sveti/one/blob/main/config/package.json) other essential packages.

</footer>
</article>

The Community maintains it all -- you only need to take care of:

1. [package.json](//github.com/open-sveti/one-starter/blob/main/.one.nosync/package.json) with your site metadata;
2. [default.njk](//github.com/open-sveti/one-starter/blob/main/.one.nosync/_includes/default.njk) layout and [styles.css](//github.com/open-sveti/one-starter/blob/main/.one.nosync/_public/styles.css);
3. and your [content](//github.com/search?q=repo%3Aopen-sveti%2Fone-starter++language%3Amd&type=code).

<mark>That's it:</mark> no JS config, no JS helpers, no CLI scripts, no base templates, no base styles to maintain!

Such a "thin client" architecture makes **➀ne Starter** arguably the smallest and easiest to maintain templates for Build Awesome (11ty) [ever created](//buildawesome.one/starters/).

---

## <sup style><del>Merging</del><br></sup> <ins>Getting updates</ins> <br><sub style>has never been easier</sub>

```sh
cd .one.nosync/
npm up --save
```

➀ne Config package automatically tracks ➀ne Plugin, ➀ne CLI, Blades CSS, and a dozen other packages.

---

## <sup style>Why `.one.nosync`?</sup>

- ### <i class="fa-brands fa-obsidian fa-width-auto"></i> Obsidian-friendly
  Dot-prefixed folders like `.one` are ignored by Obsidian, so you can safely open your project without performance issues.
- ### <i class="fa-brands fa-apple fa-width-auto"></i> iCloud-friendly
  Folders ending with `.nosync` are ignored by iCloud, keeping bulky folders like `node_modules/` out of the cloud.

<!--{.unlist .grid}-->

<article style="display: flex; gap: 0.5rem"><big style="font-size: 2.25em">📱</big>

So `.one.nosync` works seamlessly with _both_ Obsidian and iCloud, **including the Obsidian mobile app!**

</article>

<details><summary>Advanced iCloud + Git workflow</summary>

Keep the `.git` registry outside of your iCloud project folder, for example:

```sh
cd ~/"Library/Mobile Documents/com~apple~CloudDocs/PROJECT/"
git clone https://github.com/YOUR_USER/PROJECT.git --separate-git-dir ~/Developer/PROJECT.git
```

</details>

---

## Content-first <br><sub style>by design</sub>

By [literally] hiding inside the `.one.nosync/` subfolder, it declutters the project root for your content. Feel the difference:

<table class="borderless">
<tr><th>

https://github.com/open-sveti/one-starter

</th><th><p>vs.</p></th><th>

https://github.com/11ty/eleventy-base-blog

</th></tr>
<tr><td><!-- $ tree -L 1 -a -F --dirsfirst -I '.git' --noreport | pbcopy -->

```treeview
├── .one.nosync/
├── .github/
├── blog/
├── media/
├── LICENSE.md
└── README.md
```

</td><td></td><td>

```treeview
├── .github/
├── _config/
├── _data/
├── _includes/
├── content/
├── css/
├── public/
├── .editorconfig
├── .gitattributes
├── .gitignore
├── .nojekyll
├── .nvmrc
├── LICENSE
├── README.md
├── eleventy.config.js
├── netlify.toml
├── package-lock.json
├── package.json
└── vercel.json
```

</td></tr></table>

---

## Features included <br><sub style>out of the box</sub>

<big>

- [Blog](//starter.buildawesome.one/blog/)
- [CMS](//starter.buildawesome.one/admin/)
- [Feed](//starter.buildawesome.one/feed.xml)
- [Sitemap](//starter.buildawesome.one/sitemap.xml)

<!--{.columns}-->

</big>

---

## Local development <br><sub style>as simple as</sub>

```sh
cd .one.nosync/
npm install    # dependencies
npm start      # development
npm run stage  # serve production version locally
               # ready to deploy! 🚀
```

---

## <sup style>Deploy options</sup>

<section class="grid"><div>

### GitHub Pages

[![](https://github.com/open-sveti/one-starter/actions/workflows/pages.yml/badge.svg)](https://open-sveti.github.io/one-starter/)

1. Go to [one-starter](https://github.com/open-sveti/one-starter) repo  
   and click **Use this template > New**.
2. Give it a name and **Create**.
3. Go to **Settings > Pages**  
   and set **Source: GitHub Actions**.
4. Go to **Actions** and find  
   **Deploy to GitHub Pages** workflow.
5. Run it for the `main` branch.
6. _Done!_ <!--{style="--list-marker:'✔ '"}-->

</div><div>

### Netlify

[![](https://api.netlify.com/api/v1/badges/346efcff-c92c-4f1c-bf3c-047049fc6a8c/deploy-status)](https://one-starter.netlify.app/)

1. [![](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/open-sveti/one-starter&base=.one.nosync/)
2. **Connect to GitHub** or GitLab.
3. **Save & Deploy**.
4. _Done!_ <!--{style="--list-marker:'✔ '"}-->

</div></section>

---

## [Live demo](https://www.youtube.com/watch?v=e3FcrEE7stc&t=1786s) <br><sub style>from Sveltia CMS Launch Party</sub>

<hr hidden>

<sub hidden>// A [Sveti Foundation](//sveti.foundation/) project ✨</sub>
