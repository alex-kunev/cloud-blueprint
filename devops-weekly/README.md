# DevOps Weekly

A zero-maintenance Jekyll blog that publishes the weekly **DevOps & Cloud News Digest** that Claude generates every Friday.

## How it works

- Each digest is a Markdown file in `_digests/`, kept **exactly as Claude produces it** (`devops-cloud-digest-YYYY-MM-DD.md`, with its YAML front matter).
- The issue date, title and tags come from the front matter, so the file name does not matter and you don't have to rename anything.
- Netlify rebuilds and redeploys the site on every push.

```
.
├── _digests/            # one Markdown file per weekly issue — the only folder you touch
├── _includes/head.html  # minima <head> override (points RSS at the digests feed)
├── assets/main.scss     # small style tweaks on top of the minima theme
├── index.html           # home: latest issue + previous issues
├── archive.md           # all issues grouped by year
├── tags.md              # issues grouped by tag
├── _config.yml
├── Gemfile / Gemfile.lock
└── netlify.toml         # build command, publish dir, Ruby version
```

Generated pages:

| URL | Content |
|---|---|
| `/` | Latest issue with excerpt, plus the previous 10 |
| `/issues/devops-cloud-digest-YYYY-MM-DD/` | A single issue |
| `/archive/` | All issues by year |
| `/tags/` | Issues by tag |
| `/feed.xml` | Atom/RSS feed of the issues |

## Publishing a new issue (weekly, ~30 seconds)

1. Open the repo on GitHub, go to `_digests/`, then **Add file → Upload files**.
2. Drop in the `devops-cloud-digest-YYYY-MM-DD.md` file Claude sent you, then **Commit changes** directly to `main`.
3. Netlify picks up the push and the issue is live in about a minute.

The file only needs front matter with at least `title` and `date`, which Claude's digest already has.

## Deploying to Netlify (one time)

1. **Add new site → Import an existing project → GitHub**, then pick this repo.
2. Netlify reads `netlify.toml`, so leave the build settings empty:
   - Build command: `bundle exec jekyll build`
   - Publish directory: `_site`
   - Ruby version: `3.3.6` (via `RUBY_VERSION`)
3. Deploy, then set `url:` in `_config.yml` to the site URL (e.g. `https://devops-weekly.netlify.app`) so the RSS feed and SEO tags use absolute links.

> If the blog stays inside a monorepo (currently in `cloud-blueprint/devops-weekly/`), set **Base directory** to `devops-weekly` in Netlify's build settings.

### Alternative: GitHub Pages

If you'd rather not have an external host: enable Pages and use the official "Jekyll" GitHub Actions starter workflow. It works with this setup because it uses the `Gemfile` rather than the restricted `github-pages` gem.

## Running locally

```bash
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve --livereload
# http://localhost:4000
```

## Optional: full automation

The scheduled task that writes the digest can also commit it to this repo, which removes the manual upload step. Attach this repo to the scheduled task and add to its prompt:

```
After writing the file, copy it to `_digests/` in the devops-weekly repository,
commit it with the message "Add digest YYYY-MM-DD" and push to `main`.
```

## Notes

- `kramdown.hard_wrap: true` is enabled because the digest puts the bold title, summary and source link on consecutive lines. Without it, they would merge into one paragraph.
- Theme: [minima 2.5](https://github.com/jekyll/minima). Sass deprecation warnings during the build come from the theme and are harmless.
