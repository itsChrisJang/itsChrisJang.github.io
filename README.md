# Junhwan (Chris) Jang

[English](https://itschrisjang.github.io/) · [한국어](https://itschrisjang.github.io/ko/) · [CV](https://itschrisjang.github.io/cv/) · [Talks & Writing](https://itschrisjang.github.io/writing/)

This repository contains the source for my personal website. I write about backend engineering and share my research interests in simulation, digital twins, and optimization.

## Local preview

Use Ruby 3.3, Bundler, and Node.js 22.

```sh
bundle install
npm ci
bundle exec jekyll serve
```

Open [localhost:4000](http://localhost:4000/). The English and Korean pages live in [`_pages/`](_pages/) and share [education](_data/education.yml) and [work experience](_data/career.yml) data.

Built with [Jekyll](https://jekyllrb.com/) and [al-folio](https://github.com/alshedivat/al-folio). [GitHub Actions](.github/workflows/deploy.yml) publishes the site to GitHub Pages on pushes to `main`.
