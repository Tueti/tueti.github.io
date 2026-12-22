# tueti.space

Lies vor Arbeitsbeginn `~/development/AGENTS.md`, sofern die Datei existiert
und ihre Regeln noch nicht im Kontext sind. Bei Widersprüchen haben die
projektspezifischen Regeln Vorrang.

Prüfe beim Einstieg mit `git status --short --branch` den aktuellen Branch und offene Änderungen. Lies für die Aufgabe relevante Diffs, bevor du daran weiterarbeitest.

## Project Structure & Module Organization

This repository contains the German-language Hugo site for `tueti.space`. Site configuration lives in `hugo.yaml`. Articles are leaf bundles under `content/posts/<slug>/`; keep each post's `index.md`, `featured-image.webp`, and other local images together. Standalone pages and taxonomy definitions also live in `content/`. Site-specific templates belong in `layouts/`, custom styling in `assets/css/extended/custom.css`, and files copied unchanged to the published site in `static/`.

`themes/PaperMod/` is a Git submodule. Do not edit it directly; override templates in the root `layouts/` tree or extend styles under `assets/`. Generated output in `public/` is not source and should not be committed.

## Build, Test, and Development Commands

- `git submodule update --init --recursive` installs the PaperMod theme after cloning.
- `hugo server -D` starts a live-reloading local server and includes draft posts.
- `hugo --gc --minify` performs the production build used for validation.
- `hugo new content posts/<slug>/index.md` creates a draft from `archetypes/default.md`.
- For an editorial and SEO review, use the [review-post skill](.agents/skills/review-post/SKILL.md) with the post path, e.g. `$review-post content/posts/<slug>/index.md` in Codex or `/review-post content/posts/<slug>/index.md` in Claude Code.

Use Hugo Extended; CI currently builds with version `0.164.0`. A push to `main` on Forgejo is mirrored to GitHub within seconds; the mirrored push triggers `.github/workflows/pages.yml` and deploys to GitHub Pages.

## Repository Hosting & Mirror

- **Source of truth is the self-hosted Forgejo** (`origin` = `forgejo:Christian/tueti.github.io.git`). Clone, branch, commit, push and open pull requests there only.
- **GitHub (`Tueti/tueti.github.io`) is a read-only push mirror** that exists only for GitHub Pages and Actions. Forgejo force-pushes to it on every push and every 8 hours, using a repo-scoped deploy key.
- **Never commit, merge, edit files or push directly on GitHub** (web UI, `gh`, GitHub MCP or a `github` remote). Anything written there is overwritten by the next mirror sync.
- If the deploy does not start after a push, check the push mirror status in Forgejo (repository settings → mirror settings) before touching GitHub.

## Branches & PR Approval

- `draft` is the permanent integration branch. `main` is the production branch. Keep both locally and on Forgejo, including after a release. The branch name `draft` is independent of Hugo's `draft` front matter.
- Fetch `origin` and start each task on a short-lived branch (`feat/…`, `fix/…` or `chore/…`) from `origin/draft`. Push the work branch and open a Forgejo PR targeting `draft`.
- **Christian reviews, approves and merges every PR, including PRs into `draft`.** Leave PRs open for him. Only approve, merge or enable auto-merge if Christian explicitly authorizes that action for the PRs in question. Permission to open a PR does not grant permission to merge it.
- After verifying a PR was merged, delete only its short-lived work branch locally and on Forgejo. Never delete `draft` when merging a release PR.
- Bundle changes for publication in one Forgejo PR from `draft` to `main`. After the release, fast-forward `draft` to the merged `main` commit if possible. If the branches have diverged, preserve new work and open a synchronization PR from `main` to `draft`. Never force-push either branch.

## Content, Style & Naming Conventions

Use lowercase, hyphen-separated directory names and URL slugs, for example `content/posts/mein-neuer-beitrag/`. Write posts in German and follow neighboring YAML front matter. Include `author`, `title`, `slug`, `date`, `draft`, `description`, `summary`, `tags`, `categories`, `series`, and a `cover` block when applicable. New articles remain drafts until explicitly ready. Prefer WebP images, descriptive lowercase filenames, meaningful alt text, and relative paths within the page bundle.

Match existing formatting in YAML, HTML, CSS, and Markdown: two-space YAML indentation, readable template blocks, and focused overrides. Avoid reformatting unrelated files.

## Theme Overrides & Extensions

Keep customizations outside the PaperMod submodule. Important overrides are:

- `layouts/baseof.html` for the shared page shell and theme initialization.
- `layouts/custom_page.html` for Impressum and Über mich.
- `layouts/indexed_archive.html` for the category, tag, and series index.
- `layouts/rss.xml` for the customized feed.
- `layouts/_partials/footer.html` and `layouts/_partials/templates/opengraph.html` for footer and metadata behavior.
- `layouts/_shortcodes/image_with_caption_and_link.html` for linked, captioned images.

Use the shortcode as `{{< image_with_caption_and_link src="image.webp" alt="Alt text" caption="Caption" link="https://example.com" >}}`. When PaperMod changes, rebase complete template copies against upstream and retain only documented project-specific differences.

## Testing Guidelines

There is no dedicated automated test suite or coverage target. Before submitting, run `hugo --gc --minify`; warnings, broken shortcodes, or build failures must be resolved. Also preview changed pages with `hugo server -D` and check navigation, responsive layout, images, links, code blocks, and both light and dark themes when styling changes.

## Commit & Pull Request Guidelines

History uses short, imperative, change-focused subjects, often in German (for example, `typos fix` or `Neuer Beitrag`). Keep each commit scoped to one content or site change. Pull requests (on Forgejo, never on GitHub) should explain what changed, identify affected pages, confirm a successful Hugo build, and include before/after screenshots for visual changes. Link an issue when one exists and call out draft-state, permalink, configuration, or submodule changes explicitly.
