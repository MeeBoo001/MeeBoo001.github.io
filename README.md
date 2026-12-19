# Aijia Zhang's Academic Website

This is the source code for my academic website, hosted on GitHub Pages at [aijiadh.com](https://aijiadh.com).
It is based on the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template.

## Editing

- `_config.yml`: site title and the sidebar (name, bio, location, links, photo).
- `_pages/about.md`: home page (bio, research interests, news).
- `_pages/talks.md`: conference presentations and talks.
- `_data/navigation.yml`: links in the top menu.
- `files/cv.pdf`: the CV linked from the top menu.
- `images/`: put a profile photo here and set `author.avatar` in `_config.yml` to its filename.

## Local Development
To run this site locally:

1. Install Ruby and Bundler.
2. Run `bundle install` to install dependencies.
3. Run `bundle exec jekyll serve` to start the server at `http://localhost:4000`.
