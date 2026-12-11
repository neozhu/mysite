# Project Instructions

Prefer simple, direct solutions. Do not over-engineer.

## Scope

* Make only changes required by the current task.
* Do not refactor, rename, reformat, or clean up unrelated pages, templates, CSS, or static assets.
* Follow the existing Hugo structure, bilingual conventions, and Hugobricks patterns.
* Stop and clarify when a requested change is ambiguous, risky, or materially expands scope.

## Project Overview & Ownership

This repository is the **BlazorStudio** (`https://blazorserver.com/`) bilingual static site built with **Hugo Extended** (**v0.141.0+** required for local WeChat sharing QR generation via `images.QR`), serving English (`en` at `/`) and Simplified Chinese (`cn` at `/cn/`). Configuration lives in `config.yaml` (`assetDir: static`, `enableGitInfo: true`, `disableKinds: [taxonomy, term]`, and `markup.goldmark.renderer.unsafe: true`).

| Area | Owning files / directories |
| --- | --- |
| Site configuration, language roots, permalinks (`/projects/:slug`, `/showcases/:slug`) | `config.yaml` |
| Global theme settings & localized site data (menus, footer, FAQs, forms, reviews) | `data/settings.yaml`, `data/en/*.yaml`, `data/cn/*.yaml` |
| Bilingual Markdown pages (`_index.md`, `projects/`, `showcases/`, `bricks/`, `about.md`, `contact.md`, `404.md`, `privacy-policy.md`) | `content/en/`, `content/cn/` |
| Theme & customized Hugo templates, partials, shortcodes (no root `layouts/` directory) | `themes/hugobricks/layouts/` |
| SEO head tags, canonical, `hreflang`, Open Graph, Twitter Cards, Schema.org `@graph` | `themes/hugobricks/layouts/partials/seo_head.html`, `themes/hugobricks/layouts/partials/seo_home.html` |
| Social share buttons (X, Facebook, WeChat QR, Reddit) & share text extraction | `themes/hugobricks/layouts/partials/article_share.html`, `themes/hugobricks/layouts/partials/article_share_meta.html`, `themes/hugobricks/layouts/partials/article_summary.html` |
| Image WebP processing & Markdown link render hooks | `themes/hugobricks/layouts/_default/_markup/render-image.html`, `themes/hugobricks/layouts/_default/_markup/render-link.html` |
| Brick & UI shortcodes (`brick_title`, `brick_projects`, `brick_showcases`, `button`, `button2`, `ctaform`, `home_faq`, etc.) | `themes/hugobricks/layouts/shortcodes/` |
| Site CSS overrides & theme stylesheets | `static/css/style.css`, `themes/hugobricks/static/css/` |
| Media assets (`illustrations/`, `illustrations/cuate/` covers, `photos/<project>/`, `branding/`) | `static/uploads/` |
| Search/AI crawler rules & LLM site index | `static/robots.txt`, `static/llms.txt` |
| Production container & Nginx routing (`301` aliases, `410 Gone`, localized `404`, caching) | `Dockerfile`, `nginx.conf` |
| Git-ignored build output, processed cache, and local scratch artifacts | `public/`, `resources/`, `sandbox/`, `.hugo_build.lock` |

Put content updates in `content/en/` and `content/cn/`, localized site metadata in `data/en/` and `data/cn/`, and media files under `static/uploads/`. Avoid editing `themes/hugobricks/` unless a layout, shortcode, or SEO partial change is explicitly required.

## Content, SEO & Behavioral Constraints

* **Maintain bilingual parity:** Keep paired English and Chinese pages at identical relative paths under `content/en/` and `content/cn/` so `.AllTranslations` produces accurate `hreflang` (`en`, `zh-CN`, `x-default`) tags and language switcher links.
* **Preserve existing permalinks:** Never change an existing page's `slug` unless a URL change is explicitly requested; existing slugs are cross-linked internally, in `static/llms.txt`, and externally. Keep the original `date` and add or update `lastmod` on substantial edits.
* **Frontmatter contract (`projects/` and `showcases/`):** Include unique YAML keys for `title`, `image` (`/uploads/...`), `date`, `tags` (at least 3 relevant tags for share hashtags and `article:tag`), `description`, `summary` (used by `article_share_meta.html` for share text and cards), `seo.title`, `seo.description`, and `slug`.
* **Asset pipeline (`assetDir: static`):** Every `/uploads/...` path in frontmatter or Markdown must exist under `static/uploads/`. Hugo resolves static assets via `resources.Get`, converts PNG/JPG images to `.webp` during build, and reads OG image dimensions from the source file. Never delete existing files under `static/uploads/` without checking references across `content/`, `data/`, and `themes/`. Validate any new or edited `.svg` file as well-formed XML.
* **Respect Nginx routing & crawler rules:** Do not add pages whose routes match `nginx.conf` `410 Gone` rules (`/tags/`, `/categories/`, `/bricks/`, `/blog/`, `/elements/`, `/get-started/`, `/posts/`, `/docs/`, `/products/`, `/services/`, `/team/`, `/webshop/`, `/cart/`, `/faq/`, etc.). Keep retired paths crawlable in `static/robots.txt` so search engines observe `410`/`404`. Update `static/llms.txt` when adding or substantially repositioning flagship projects or showcases.
* **Keep generated artifacts uncommitted:** Never force-add `public/`, `resources/`, `sandbox/`, or `.hugo_build.lock` to Git.

## Verification

Run the narrowest meaningful verification after every change:

* **Local live preview:**
  ```bash
  hugo server -D --port 1313 --bind 127.0.0.1
  ```
* **Fast local build check:**
  ```bash
  hugo --gc --minify
  ```
* **Production build & Docker image** (`Dockerfile` copies `public/`, so Hugo must run first):
  ```bash
  hugo --cleanDestinationDir --minify --baseURL https://blazorserver.com/
  docker build . -t blazorstudiodev:<tag>
  ```
* **Post-edit checklist:**
  1. Confirm `hugo --gc --minify` exits `0` without template, shortcode, or image processing errors.
  2. Verify every referenced `/uploads/...` path exists under `static/` and any added or modified `.svg` parses as valid XML.
  3. Verify expected output HTML exists under `public/` for both English and Chinese permalinks.
  4. Check `git status -s` to ensure only intended source and asset files were added or modified.

Do not claim a build, layout, or visual check succeeded unless it was actually verified. State skipped or unavailable checks (such as browser rendering) explicitly.

## Code Discovery

Use `codebase-memory-mcp` when it is already available:

1. `search_graph`
2. `trace_path`
3. `get_code_snippet`
4. `query_graph`
5. `get_architecture`

Fall back to normal repository search and file-reading tools when `codebase-memory-mcp` is unavailable, when graph results are insufficient, or when inspecting Markdown, YAML, Hugo templates, CSS, `nginx.conf`, and static assets. Do not install, initialize, rebuild, or configure `codebase-memory-mcp`.
