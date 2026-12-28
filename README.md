<div align="center">

<h1>hannesvoss.github.io</h1>

<p><b>The source of a personal academic website with publications, blog and CV, built with Jekyll and served by GitHub Pages.</b></p>

<p>
<img src="https://img.shields.io/badge/Jekyll-GitHub%20Pages-CC0000?logo=jekyll&logoColor=white" alt="Jekyll on GitHub Pages">
<img src="https://img.shields.io/badge/theme-Minimal%20Mistakes%203.4.2-252A34" alt="Theme: Minimal Mistakes 3.4.2">
<img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT">
<img src="https://img.shields.io/badge/status-working-brightgreen" alt="Status: working">
</p>

<img src="docs/images/home.webp" alt="Start page with author profile in the sidebar and an About me text" width="640">

<p>Start page of the published site.</p>

<p><a href="https://hannesvoss.github.io">Open the website</a></p>

</div>

## How it works

The site is based on the academicpages template. Content is written in Markdown, and Jekyll combines it with the layouts in [`_layouts`](_layouts) and [`_includes`](_includes).

| Part of the site | Source |
|---|---|
| Start page | [`_pages/about.md`](_pages/about.md) |
| Publications | [`_pages/publications.md`](_pages/publications.md) |
| Blog | [`_pages/blog.html`](_pages/blog.html), which lists the files in [`_posts`](_posts) |
| CV | [`_pages/cv.md`](_pages/cv.md) |
| Menu | [`_data/navigation.yml`](_data/navigation.yml) |
| Title, author profile, plugins | [`_config.yml`](_config.yml) |

Compared to the template, the text is set in Latin Modern Roman ([`_sass/_variables.scss`](_sass/_variables.scss)), and the talks, teaching and portfolio sections are removed. Formulas are rendered with MathJax. Folders ending in `_temp` hold template examples and drafts that Jekyll does not publish.

## Getting started

Ruby with Bundler is required. The [`Gemfile`](Gemfile) installs the `github-pages` gem and hawkins, which provides the `liveserve` command.

```sh
bundle install
bundle exec jekyll liveserve
```

The local site is served at `http://localhost:4000`.

## Limitations

- The only blog post consists of a summary sentence and empty section headings.
- Publications are written by hand in two places, the publications page and the CV. The `_publications` collection is empty.
- Some template content is still published, for example the sample PDFs in [`files`](files), the page `/non-menu-page/` and the talk map.
- `_config.yml` selects the `dark` skin, but no stylesheet in this repository reads that setting. The published site is light.

## Credits

Based on [academicpages](https://github.com/academicpages/academicpages.github.io), which was forked by [Stuart Geiger](https://github.com/staeiou) from the [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) Jekyll theme, © 2016 Michael Rose, released under the MIT License. See [`LICENSE`](LICENSE).
