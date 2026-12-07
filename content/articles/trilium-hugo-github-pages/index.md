{
  "title": "Building a personal blog with Trilium Notes, Hugo and GitHub Pages",
  "date": "2026-12-07",
  "draft": false,
  "tags": [
    "Hugo",
    "Trilium",
    "GitHub"
  ]
}

I wanted a public website where I could share selected technical articles, experiments and research findings without maintaining a second copy of every note I write. The idea is to keep Trilium Notes as my private authoring environment and use Hugo and GitHub Pages for publishing.

This article documents a working setup, from the private authoring environment to a publicly deployed Hugo site. I verified a local test export and the initial public website in December 2026.

## 1\. The architecture

Each component has a specific responsibility:

*   **Trilium Notes:** the source of truth for articles, drafts, research notes and attachments.
*   **Hugo:** converts selected Markdown articles and templates into static HTML.
*   **PaperMod:** provides the website's presentation, navigation, archive, tags and search.
*   **GitHub:** stores the public website source and approved publication versions in Git.
*   **GitHub Pages:** serves the generated website.
*   **GitHub Actions:** builds and deploys the public source when I explicitly run the workflow.

The intended workflow is:

```
Private Trilium note
        |
        v
Explicit selection and export
        |
        v
Local Hugo preview and review
        |
        v
Approved public files only
        |
        v
GitHub repository -> GitHub Actions -> GitHub Pages
```

The Git repository is not a backup of Trilium. A public repository exposes both its files and commit history, so private drafts must stay outside the published source. Marking an article as a Hugo draft prevents it from appearing in the generated site but does not make a tracked file private.

## 2\. Create the GitHub repository

Sign in to GitHub and create a new repository at [https://github.com/new](https://github.com/new).

For a personal GitHub Pages website, the repository name is:

```
<username>.github.io
```

Replace the placeholder with your actual GitHub username. The default website address will be `https://<username>.github.io/` once GitHub Pages is configured and deployed.

The settings I chose were:

| Setting | Choice |
| --- | --- |
| Visibility | Public |
| README | No |
| .gitignore | No (added locally later) |
| License | None initially |
| Git object hash algorithm | SHA-1 (default) |

The repository description is optional. A public repository allows others to read, clone and fork it, but not to push changes unless they have write permissions. The default SHA-1 Git object format offers broad tool compatibility; the newer SHA-256 format was not necessary for this project.

At this stage, the remote repository is empty. Nothing is published.

## 3\. Install Hugo on Ubuntu

On Ubuntu, I installed Hugo through Snap:

```sh
sudo snap install hugo
hugo version
git --version
```

The installed Hugo version at the time of this setup (December 6, 2026) was 0.171.0. Git was already installed. If Git is missing on an Ubuntu installation, it can be installed using the package manager.

Hugo is a static site generator; no database or permanently running application server is required to serve the built website.

## 4\. Initialize the local website

Choose a suitable workspace directory and initialize a new project. Use your actual GitHub username in place of the placeholder.

```sh
USERNAME=your-github-username
mkdir -p ~/workspace
cd ~/workspace
hugo new site "$USERNAME.github.io"
cd "$USERNAME.github.io"
git init -b main
git remote add origin "https://github.com/$USERNAME/$USERNAME.github.io.git"
```

The workspace directory must already exist. Hugo creates the project structure, including configuration, content, templates, static resources and themes.

A Git remote merely establishes where a repository could be pushed later. Adding one does not upload anything.

## 5\. Install and configure PaperMod

I chose PaperMod because its minimal layout prioritizes readability and supports technical articles, syntax highlighting, archives and search.

From the root of the Hugo project:

```sh
git submodule add --depth=1 https://github.com/adityatelange/hugo-PaperMod.git themes/PaperMod
```

A Git submodule records a specific theme revision. When cloning this repository later, initialize its submodules too:

```sh
git submodule update --init --recursive
```

Configure `hugo.toml` with the public site address, author and theme. The following is a reusable version of the configuration; use your actual username and name. Current Hugo releases prefer `locale` over the older `languageCode` setting.

```
baseURL = "https://<username>.github.io/"
locale = "en-us"
title = "Your name"
theme = "PaperMod"
enableRobotsTXT = true
buildDrafts = false

[params]
  author = "Your name"
  description = "Engineering, science, research and exploration."
  defaultTheme = "auto"
  ShowReadingTime = true
  ShowPostNavLinks = true
  ShowBreadCrumbs = true
  ShowCodeCopyButtons = true
  ShowToc = true
  mainSections = ["articles"]

[params.homeInfoParams]
  Title = "Your name"
  Content = "Engineering, science, research and exploration."

[outputs]
  home = ["HTML", "RSS", "JSON"]

[[menu.main]]
  name = "Articles"
  url = "/articles/"
  weight = 10
[[menu.main]]
  name = "Archive"
  url = "/archive/"
  weight = 20
[[menu.main]]
  name = "Search"
  url = "/search/"
  weight = 30
[[menu.main]]
  name = "About"
  url = "/about/"
  weight = 40
```

The JSON home output supplies PaperMod's search index.

Create an article section and three basic pages. Each Markdown file can start with TOML front matter enclosed in three plus signs.

```
content/
├── articles/
│   └── _index.md
├── about.md
├── archive.md
└── search.md
```

For `content/articles/_index.md`, use:

```
+++
title = "Articles"
+++
```

For `content/archive.md`:

```
+++
title = "Archive"
layout = "archives"
+++
```

For `content/search.md`:

```
+++
title = "Search"
layout = "search"
+++
```

For `content/about.md`, use front matter with `title = "About"`, followed by your short introduction in Markdown.

Add a `.gitignore` to avoid committing generated output, temporary files and common private exports:

```
/public/
/resources/_gen/
/.hugo_build.lock
*.zip
*.atom
.env*
```

This is not a comprehensive data-loss prevention mechanism. In particular, keep private exports outside the repository entirely and inspect any proposed commit.

## 6\. Build and preview the site

Run:

```sh
hugo --minify
hugo server
```

The first command builds the static output in `public/`. The second serves a local development preview on [http://localhost:1313](http://localhost:1313). The local server is for previewing, not a public deployment.

The initial site built successfully, generating 15 pages including taxonomy and auxiliary outputs. The home page, Articles, Archive, Search and About were configured. With no articles, the design was understandably sparse.

## 7\. Write and selectively export an article from Trilium

In Trilium Notes, create a Markdown note. A rich-text note can also be exported as Markdown. Keep the complete research archive private.

When ready to prepare an article for publication:

1.  Open the selected note's actions menu and choose **Export note**.
2.  Choose **Only this note** rather than the note and all its descendants.
3.  Select **Markdown**. When images or attachments are needed, inspect the available ZIP export option and its contents.
4.  Save the export outside the Git repository, for example in Downloads.

For this first test, I exported one note containing the text `Test Note`. Trilium created a file named `New note.md`.

The Markdown export is a snapshot. Trilium remains the original document; editing or publishing a new version should begin there.

## 8\. Import the exported note into Hugo and preview it

Hugo supports leaf page bundles, in which each article has its own directory containing an `index.md` file and any selected images. This simplifies relative links.

For the test, I created:

```
content/articles/test-note/index.md
```

The file contained:

```
+++
title = "Test Note"
date = 2026-12-06
draft = true
+++

Test Note
```

I also added the exact test directory to `.gitignore`:

```
/content/articles/test-note/
```

Then I verified that the draft builds:

```sh
hugo --buildDrafts
git check-ignore content/articles/test-note/index.md
hugo server -D
```

Open [http://localhost:1313/articles/test-note/](http://localhost:1313/articles/test-note/) to view the draft. The displayed article confirmed that the single-note Markdown export could be rendered successfully in Hugo. The original Trilium note and downloaded file remained unchanged. No commit, push or public deployment of the test note occurred.

The test establishes basic Markdown compatibility, not complete fidelity for images, complex tables, internal links or other Trilium-specific features. Those need separate validation.

## 9\. Make article preparation repeatable

The manual test is useful, but a normal draft should never need to enter the Git repository merely to be previewed. I created a local Python helper with three operations: prepare, preview and approve.

The helper uses two separate directories:

*   `~/workspace/<username>.github.io/`: the public website source.
*   `~/workspace/.trilium-blog-preview/`: private preparation directories, outside Git.

For example, after exporting a selected note to Downloads, run the following from the Hugo repository (using the helper included in the appendix):

```sh
python3 scripts/trilium-publish.py prepare "$HOME/Downloads/My article.md" \
  --slug my-article --title "My article" --date 2026-12-06
python3 scripts/trilium-publish.py preview my-article
```

The first command copies the selected Markdown export into a private Hugo content tree, adds front matter, builds HTML and prints a SHA-256 digest. The second starts a loopback-only preview at [http://127.0.0.1:1314/articles/my-article/](http://127.0.0.1:1314/articles/my-article/). The normal Hugo development server on port 1313 still shows the local repository's working files.

Review the prepared Markdown, the rendered page and all links and images. Stop the preview with Ctrl+C when finished. If the article is ready, use the exact digest printed by prepare:

```sh
python3 scripts/trilium-publish.py approve my-article --digest <printed-sha256>
```

The helper checks the prepared bundle and asks for the exact text `APPROVE my-article` before copying it to `content/articles/my-article/`. This does not commit, push or deploy anything. A digest identifies the prepared files; it does not establish that their contents are safe to publish. Review is still necessary.

For selected images, pass `--asset /path/to/image.png` for each image and verify relative links. The helper supports individual Markdown files, refuses existing article directories and does not yet support automated revision updates or full ZIP imports. Keep the original version in Trilium. The private preview can be archived after publication; exported files are not a second authoring system.

I tested the preparation and rendering of a harmless single-note export. The test remained outside Git and was deliberately excluded from publication. The complete article-approval workflow will first be exercised with actual publication content.

## 10\. Build and publish with GitHub Actions

Create `.github/workflows/hugo.yml` in the public website repository. This is the configuration I used for the initial deployment:

```yaml
name: Publish approved Hugo site
on:
  workflow_dispatch:
permissions:
  contents: read
  pages: write
  id-token: write
concurrency:
  group: pages
  cancel-in-progress: false
jobs:
  build:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          submodules: recursive
          persist-credentials: false
      - uses: actions/configure-pages@v6
        id: pages
      - name: Install Hugo
        env:
          HUGO_VERSION: 0.171.0
        run: |
          mkdir -p "$RUNNER_TEMP/hugo"
          curl -fSL "https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_${HUGO_VERSION}_linux-amd64.tar.gz" -o "$RUNNER_TEMP/hugo.tar.gz"
          tar -xzf "$RUNNER_TEMP/hugo.tar.gz" -C "$RUNNER_TEMP/hugo"
          echo "$RUNNER_TEMP/hugo" >> "$GITHUB_PATH"
      - name: Build public site
        run: hugo build --gc --minify --buildDrafts=false --baseURL "${{ steps.pages.outputs.base_url }}/"
      - uses: actions/upload-pages-artifact@v5
        with:
          path: public
          include-hidden-files: false
  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/deploy-pages@v5
        id: deployment
```

The workflow runs only when manually dispatched on main. It checks out the pinned theme submodule, installs the same Hugo version used locally, builds without drafts and deploys the generated output. It does not connect to Trilium or require personal credentials in GitHub Actions.

To authenticate the initial Git push over HTTPS, I created a fine-grained GitHub personal access token restricted to the website repository. For this setup, the recommended permissions are Contents and Workflows read/write, plus the automatically included Metadata read permission, with a 90-day expiration. Store it in a password manager rather than in a source file or command history.

Review the exact staged files before the initial commit. For the scaffold, I committed only the public configuration, theme submodule, page templates and deployment workflow. I used a GitHub no-reply commit address instead of a personal contact address.

```sh
git add -- .gitignore .gitmodules hugo.toml archetypes/default.md content/about.md content/archive.md content/search.md content/articles/_index.md themes/PaperMod .github/workflows/hugo.yml
git diff --cached --name-only
git diff --cached
git commit -m "Initialize personal Hugo website"
git push -u origin main
```

In the repository's Settings → Pages, select GitHub Actions as the source. Open Actions → Publish approved Hugo site → Run workflow, choose main and run it. When the workflow succeeds, visit the public site and check its navigation and content.

I verified that the initial public site was available at its GitHub Pages address, and that the Articles section remained empty as intended.

For a later approved article, explicitly stage its bundle, inspect the diff, commit and push:

```sh
git add -- content/articles/my-article/
git diff --cached --name-only
git diff --cached
git commit -m "Publish my article"
git push origin main
```

Then run the same deployment workflow. The Git push is already a public disclosure because the repository is public, even before the site is rebuilt. The publish decision must therefore happen before committing and pushing, not just before running GitHub Actions.

## 11\. Add privacy-friendly visitor analytics

GitHub repository traffic statistics are not the same as website visitor statistics. I chose Cloudflare Web Analytics for the public site rather than adding tracking cookies.

In the Cloudflare dashboard, open Web Analytics, add a site with the public GitHub Pages hostname and select manual JavaScript installation. Cloudflare provides a beacon snippet identifying the site. The beacon identifier is public; it must not be confused with a confidential Cloudflare API token.

PaperMod provides an extension point for additional head content. In the version of PaperMod used here, create `layouts/_partials/extend_head.html` in your own repository, not inside the theme submodule:

```html
{{- if and hugo.IsProduction (eq (urls.Parse .Site.BaseURL).Host "<username>.github.io") }}
<script type="module" src="https://static.cloudflareinsights.com/beacon.min.js" data-cf-beacon='{"token":"YOUR_PUBLIC_BEACON_ID"}'></script>
{{- end }}
```

Replace the hostname and beacon identifier with your own values. This checks both the production environment and the public hostname, so local previews on ports 1313 and 1314 are excluded. After checking that the production output contains the snippet and the local output does not, stage only the new template, commit, push and manually run the deployment workflow.

I verified that the live home, Articles and About pages returned HTTP 200 and contained the analytics beacon. The local development and private-preview builds excluded it. Analytics can also count visits by the site's owner, and the recorded metrics depend on browsers allowing the beacon.

## 12\. Optional: use a custom domain

A custom domain can be configured after the default GitHub Pages address works. This remains optional and has not yet been configured.

## Appendix: local publishing helper

Save the following as `scripts/trilium-publish.py` inside the Hugo workspace. It is a local convenience tool, not a service connected to the private notes database.

```python
#!/usr/bin/env python3
"""Prepare one explicitly selected Markdown export outside Git; promote only after review."""
import argparse, datetime, hashlib, json, os, re, shutil, subprocess, tempfile
from pathlib import Path

ROOT = Path(__file__).resolve().parents[1]
STAGING = Path.home() / "workspace" / ".trilium-blog-preview"
os.umask(0o077)

def die(message):
    raise SystemExit(message)

def valid_slug(value):
    if not re.fullmatch(r"[a-z0-9]+(?:-[a-z0-9]+)*", value) or value == "test-note":
        die("Use a lowercase hyphen-separated slug, other than test-note.")
    return value

def digest(directory):
    result = hashlib.sha256()
    for file in sorted(directory.rglob("*")):
        if file.is_symlink():
            die("Symbolic links are not accepted.")
        if file.is_file():
            result.update(file.relative_to(directory).as_posix().encode() + b"\0")
            result.update(hashlib.sha256(file.read_bytes()).digest())
    return result.hexdigest()

def prepare(args):
    slug = valid_slug(args.slug)
    source = Path(args.file).expanduser().resolve(strict=True)
    if source.suffix.lower() != ".md" or not source.is_file():
        die("Select one Markdown export, not a directory or ZIP.")
    if ROOT in source.parents:
        die("Use an export outside the public Git repository.")
    body = source.read_text(encoding="utf-8-sig")
    if body.lstrip().startswith(("+++", "---")):
        die("Existing front matter needs manual review; export plain Markdown.")
    date = str(datetime.date.fromisoformat(args.date))
    target = STAGING / slug
    if target.exists():
        die(f"Preview already exists at {target}; choose a fresh slug or manually archive the old preview.")
    STAGING.mkdir(parents=True, exist_ok=True)
    temp = Path(tempfile.mkdtemp(prefix="prepare-", dir=STAGING))
    try:
        content = temp / "content"
        shutil.copytree(ROOT / "content", content, ignore=shutil.ignore_patterns("test-note"))
        bundle = content / "articles" / slug
        if bundle.exists():
            die("That article already exists. Updates require a separate reviewed revision workflow.")
        bundle.mkdir(parents=True)
        meta = {"title": args.title, "date": date, "draft": False}
        if args.tag: meta["tags"] = args.tag
        (bundle / "index.md").write_text(json.dumps(meta, ensure_ascii=False, indent=2) + "\n\n" + body + "\n", encoding="utf-8")
        for asset in args.asset:
            file = Path(asset).expanduser().resolve(strict=True)
            if not file.is_file() or file.suffix.lower() not in {".png",".jpg",".jpeg",".webp",".gif"}:
                die("Select only intended raster image attachments.")
            dest = bundle / file.name
            if dest.exists(): die("Duplicate filename.")
            shutil.copyfile(file, dest)
        checksum = digest(bundle)
        (temp / "receipt.json").write_text(json.dumps({"slug":slug,"sha256":checksum},indent=2)+"\n")
        subprocess.run(["hugo","--source",str(ROOT),"--contentDir",str(content),"--destination",str(temp/"public"),"--baseURL","http://127.0.0.1:1314/","--minify"],check=True)
        if not (temp/"public"/"articles"/slug/"index.html").is_file(): die("Expected rendered article not found.")
        temp.rename(target)
    finally:
        if temp.exists(): shutil.rmtree(temp)
    print("Prepared private preview:", target)
    print("Review all images, links and the text; nothing was added to Git.")
    print("SHA-256:",checksum)
    print("Preview with:",f"python3 {Path(__file__)} preview {slug}")

def preview(args):
    slug=valid_slug(args.slug)
    target=STAGING/slug
    if not (target/"public"/"articles"/slug/"index.html").is_file(): die("Prepare this article first.")
    print(f"Open http://127.0.0.1:1314/articles/{slug}/", flush=True)
    subprocess.run(["python3","-m","http.server","1314","--bind","127.0.0.1","--directory",str(target/"public")],check=True)

def approve(args):
    slug=valid_slug(args.slug)
    if slug == "workflow-test": die("The demonstration article is not for publication.")
    target=STAGING/slug
    bundle=target/"content"/"articles"/slug
    receipt=json.loads((target/"receipt.json").read_text())
    if receipt["sha256"] != args.digest or digest(bundle)!=args.digest:
        die("Content differs from the prepared preview; prepare and review again.")
    dest=ROOT/"content"/"articles"/slug
    if dest.exists(): die("Refusing to overwrite existing article.")
    print("The following files will enter the PUBLIC repository working tree:")
    for file in sorted(bundle.rglob("*")):
        if file.is_file(): print(" ",file.relative_to(bundle))
    print("Review the actual source, rendered page, attachments and links first.")
    if input(f"Type APPROVE {slug} to copy these exact files: ") != f"APPROVE {slug}":
        die("Cancelled. No files copied.")
    if digest(bundle)!=args.digest: die("Content changed during review.")
    shutil.copytree(bundle,dest)
    print("Copied approved files. No Git commit, push or publication was performed.")
    print("Inspect git status and the exact files before committing and pushing.")

parser=argparse.ArgumentParser(description=__doc__)
commands=parser.add_subparsers(dest="command",required=True)
p=commands.add_parser("prepare")
p.add_argument("file"); p.add_argument("--slug",required=True); p.add_argument("--title",required=True)
p.add_argument("--date",default=datetime.date.today().isoformat()); p.add_argument("--tag",action="append"); p.add_argument("--asset",action="append",default=[])
p.set_defaults(func=prepare)
p=commands.add_parser("preview"); p.add_argument("slug"); p.set_defaults(func=preview)
p=commands.add_parser("approve"); p.add_argument("slug"); p.add_argument("--digest",required=True); p.set_defaults(func=approve)
args=parser.parse_args(); args.func(args)
```

## References

*   [GitHub Pages: creating a site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)
*   [Hugo quick start](https://gohugo.io/getting-started/quick-start/)
*   [PaperMod installation](https://github.com/adityatelange/hugo-PaperMod/wiki/Installation)
*   [Trilium Markdown import and export](https://docs.triliumnotes.org/user-guide/concepts/import-export/markdown)
*   [Trilium Markdown note type and attachments](https://docs.triliumnotes.org/user-guide/note-types/markdown)
*   [Hugo deployment to GitHub Pages](https://gohugo.io/host-and-deploy/deploy-to-github-pages/)
*   [Cloudflare Web Analytics setup](https://developers.cloudflare.com/web-analytics/get-started/)
