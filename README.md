# Esquared Academy website

A Jekyll site for Esquared Academy, rebuilt from the text of the old WordPress site (archived copy from May 2024). It builds on GitHub Pages as it is.

## Where to edit things

| What | File |
|---|---|
| Phone numbers, tagline, menu, student-login link | `_config.yml` |
| Services and the subject list | `_data/home.yml` |
| Gallery captions and photos | `_data/gallery.yml` and `assets/images/gallery/` |
| Home page layout | `index.html` |
| Colours and fonts | `assets/css/style.css` |

## Publishing on GitHub Pages

1. Add this folder to GitHub Desktop and publish it as a new repository.
2. On GitHub, open the repository, then **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. The site appears at `https://<username>.github.io/<repository>/` after a minute or two.

If the repository is **not** named `<username>.github.io` and you are not using a custom domain, set `baseurl` in `_config.yml` to `/<repository>` so that the CSS and images load.

### Custom domain
In **Settings → Pages → Custom domain**, enter the domain. At your domain registrar, point the domain to GitHub Pages as described in GitHub's documentation, then set `baseurl` back to `""`.

## Previewing on your own computer (optional)

Install Ruby, then in this folder run:

```
bundle install
bundle exec jekyll serve
```

and open http://localhost:4000.
