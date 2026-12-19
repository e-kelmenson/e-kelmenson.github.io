# Elizabeth Kelmenson's Portfolio

A personal portfolio built with Jekyll and hosted on GitHub Pages.

## Local development

Install Ruby and Bundler, then install the project dependencies:

```sh
bundle install
```

Start the local development server with live reload:

```sh
bundle exec jekyll serve --livereload
```

Open [http://localhost:4000](http://localhost:4000) in your browser.

To build the site without starting the server:

```sh
bundle exec jekyll build
```

Jekyll writes generated files to `_site/`. This directory is ignored by Git and should not be committed.

## Project structure

- `index.html` contains the homepage, projects, and interests.
- `scheduler.html` contains the Scheduler project write-up.
- `_layouts/default.html` provides the shared page structure.
- `_includes/head.html` and `_includes/header.html` provide the shared document head and navigation.
- `assets/css/style.css` contains the site styles and responsive layouts.
- `assets/js/script.js` contains homepage interactions and image cycling.
- `assets/files/` contains project images, documents, and the resume.

## Deployment

Pushing or merging changes to `main` starts the GitHub Actions workflow in `.github/workflows/jekyll-gh-pages.yml`. The workflow builds the Jekyll site and deploys it to GitHub Pages. Check the repository's **Actions** tab to confirm deployment succeeded.