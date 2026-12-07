{
  "title": "Building a personal blog with Trilium Notes, Hugo and GitHub Pages",
  "date": "2026-12-07",
  "draft": false,
  "tags": [
    "Hugo",
    "Trilium",
    "GitHub"
  ],
  "lastmod": "2026-12-07"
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

The manual test is useful, but ordinary private drafts should stay outside Git until deliberately approved. The Python helper in the appendix provides a single interactive command for preparing, reviewing and optionally committing a new article. It uses Python 3, Hugo and Git; no additional Python packages are required. On Linux, it uses the default desktop browser and supports Tab completion when the Python readline module is available.

The helper creates its private preview directory alongside the Hugo repository, rather than inside it. For example:

*   `~/workspace/<username>.github.io/`: public website source.
*   `~/workspace/.trilium-blog-preview/`: private preview snapshots.

Save the helper as `scripts/trilium-publish.py` in the Hugo repository and, from that repository, run:

```sh
python3 scripts/trilium-publish.py
```

Choose **1. Prepare & preview an export**, then enter the selected Markdown export path (Tab completes paths), article title, URL slug, date, optional comma-separated tags, and paths of any selected image attachments. Press Enter after the last image. Check the title and slug rather than blindly accepting the filename-derived defaults.

The helper adds JSON front matter, copies only the selected export and attachments into the private content tree and builds a local HTML preview. The browser opens automatically at a loopback-only URL such as [http://127.0.0.1:1314/articles/my-article/](http://127.0.0.1:1314/articles/my-article/). If it does not open, use the displayed URL. The normal Hugo development server on port 1313 still shows the repository's working files. Keep port 1314 free while using the helper.

Review the rendered article, its Markdown source, relative links and all attachments. Back in the terminal:

1. Answer `y` to the approval question only when ready.
2. Type `APPROVE` to confirm the selected article. The helper verifies the prepared files against their saved SHA-256 digest and copies the exact reviewed source bundle into the public repository working tree.
3. Optionally answer `y` to stage the bundle and inspect the Git diff. Type `COMMIT` only if the staged content is appropriate for public release. Existing unrelated staged changes cause the helper to refuse the commit.
4. Push and explicitly run the GitHub Pages workflow as described in section 10. A local commit alone does not publish the article; a push to a public repository does expose its source.

If not ready to approve, answer `n`. Next time, choose **2. Resume an existing preview** and pick its number from the list of pending previews. The browser opens again, and the saved digest is checked. There is no need to remember a slug or copy a digest between commands.

To update an existing article created by this helper, choose **4. Prepare a revision of an existing article**. Select the article by number and provide the revised Markdown export and any new images. The helper retains the original URL, title, publication date, tags and existing attachments, adds a last-modified date, and prepares a private preview. Approval refuses the update if the original bundle changed after preparation, and preserves a private copy of the previous version. The optional local commit step works as for a new article. Repeat revisions archive an already-approved preview; unfinished previews can be resumed.

The helper accepts individual Markdown exports and individually selected raster images. It rejects pre-existing front matter. Importing complete ZIP archives and replacing existing image files still require separate manual review. Trilium remains the original authoring system. The older explicit prepare, preview and approve subcommands are retained for advanced use.

I tested the complete workflow in a disposable Hugo and Git repository: preparation, declining approval, resuming the saved preview, explicit approval, diff review and local commit. Only the intended sample article was committed. A separate revision test verified that the original remained unchanged before approval, the URL and original date were retained, and only the updated article was committed. Nothing was pushed or deployed during either test. The digest is an integrity check, not a guarantee of confidentiality or a replacement for reviewing the source and rendered article.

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

Review the exact staged files before the initial commit. For the scaffold, I committed only the public configuration, theme submodule, page templates and deployment workflow. I used a GitHub no-reply commit address instead of a personal contact address. Copy the exact no-reply address shown under GitHub Settings → Emails (it may include a numeric account ID), enable email privacy if desired, and configure it specifically for this repository:

```sh
git config user.name "Your name"
git config user.email "YOUR_GITHUB_NOREPLY_ADDRESS"
```

This affects future commits only; it does not change existing commit history.

```sh
git add -- .gitignore .gitmodules hugo.toml archetypes/default.md content/about.md content/archive.md content/search.md content/articles/_index.md themes/PaperMod .github/workflows/hugo.yml
git diff --cached --name-only
git diff --cached
git commit -m "Initialize personal Hugo website"
git push -u origin main
```

In the repository's Settings → Pages, select GitHub Actions as the source. Open Actions → Publish approved Hugo site → Run workflow, choose main and run it. When the workflow succeeds, visit the public site and check its navigation and content.

I verified that the initial public site was available at its GitHub Pages address, and that the Articles section remained empty as intended.

For a later new article, use the helper in section 9 to approve and optionally create the local commit. If you chose not to commit through the helper, the equivalent manual steps are:

```sh
git add -- content/articles/my-article/
git diff --cached --name-only
git diff --cached
git commit -m "Publish my article"
```

Once the intended local commit is ready, inspect the commits to be pushed and publish the source:

```sh
git status --short
git log --oneline origin/main..HEAD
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
import functools, glob, http.server, threading, webbrowser
try:
    import readline
except ImportError:
    readline = None
from pathlib import Path

ROOT = Path(__file__).resolve().parents[1]
STAGING = ROOT.parent / ".trilium-blog-preview"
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
    revision = getattr(args, "revision", False)
    date = str(datetime.date.fromisoformat(args.date))
    target = STAGING / slug
    if target.exists():
        if not revision:
            die(f"Preview already exists at {target}; choose a fresh slug or manually archive the old preview.")
        previous = json.loads((target / "receipt.json").read_text())
        original = ROOT / "content" / "articles" / slug
        if previous.get("site", str(ROOT)) != str(ROOT) or digest(original) != previous.get("sha256"):
            die("An unfinished preview exists. Resume it with option 2 or archive it yourself.")
        archive = STAGING / ".archive"
        archive.mkdir(exist_ok=True)
        target.rename(archive / f"{slug}-{datetime.datetime.now().strftime('%Y%m%d-%H%M%S-%f')}")
    STAGING.mkdir(parents=True, exist_ok=True)
    temp = Path(tempfile.mkdtemp(prefix="prepare-", dir=STAGING))
    try:
        content = temp / "content"
        shutil.copytree(ROOT / "content", content, ignore=shutil.ignore_patterns("test-note"))
        bundle = content / "articles" / slug
        base_digest = None
        if revision:
            original = ROOT / "content" / "articles" / slug
            if not original.is_dir() or original.is_symlink():
                die("Existing article not found.")
            base_digest = digest(original)
            if digest(bundle) != base_digest:
                die("Article changed during preparation.")
            meta, _ = json.JSONDecoder().raw_decode((bundle / "index.md").read_text().lstrip())
            meta["lastmod"] = datetime.date.today().isoformat()
        else:
            if bundle.exists():
                die("That article already exists. Choose the revision option.")
            bundle.mkdir(parents=True)
            meta = {"title": args.title, "date": date, "draft": False}
            if args.tag: meta["tags"] = args.tag
        (bundle / "index.md").write_text(json.dumps(meta, ensure_ascii=False, indent=2) + "\n\n" + body + "\n", encoding="utf-8")
        for asset in args.asset:
            file = Path(asset).expanduser().resolve(strict=True)
            if not file.is_file() or file.suffix.lower() not in {".png",".jpg",".jpeg",".webp",".gif"}:
                die("Select only intended raster image attachments.")
            dest = bundle / file.name
            if dest.exists(): die("Attachment already exists; keep the existing image or use a new filename.")
            shutil.copyfile(file, dest)
        checksum = digest(bundle)
        (temp / "receipt.json").write_text(json.dumps({"slug":slug,"sha256":checksum,"site":str(ROOT),"base_sha256":base_digest},indent=2)+"\n")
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
    if receipt.get("site", str(ROOT)) != str(ROOT): die("Preview belongs to a different Hugo site.")
    if receipt["sha256"] != args.digest or digest(bundle)!=args.digest:
        die("Content differs from the prepared preview; prepare and review again.")
    dest=ROOT/"content"/"articles"/slug
    base = receipt.get("base_sha256")
    def verify_base():
        if base is None:
            if dest.exists(): die("Refusing to overwrite existing article.")
        elif not dest.is_dir() or dest.is_symlink() or digest(dest) != base:
            die("Existing article changed since preview; prepare a fresh revision.")
    verify_base()
    print("The following files will enter the PUBLIC repository working tree:")
    for file in sorted(bundle.rglob("*")):
        if file.is_file(): print(" ",file.relative_to(bundle))
    print("Review the actual source, rendered page, attachments and links first.")
    print(f"\nConfirm approval of article: {slug}\nType APPROVE to copy the reviewed files.")
    if input("Confirmation (leave blank to cancel): ").strip() != "APPROVE":
        die("Cancelled. No files copied.")
    if digest(bundle)!=args.digest: die("Content changed during review.")
    verify_base()
    if base is None:
        shutil.copytree(bundle,dest)
    else:
        # Preserve the old bundle privately before promoting the reviewed version.
        backup = Path(tempfile.mkdtemp(prefix="previous-", dir=target))
        replacement = backup / "replacement"
        shutil.copytree(bundle, replacement)
        if digest(replacement) != args.digest:
            die("Copied revision differs from the approved preview.")
        verify_base()
        dest.rename(backup / "original")
        try:
            replacement.rename(dest)
        except BaseException:
            (backup / "original").rename(dest)
            raise
    print("Copied approved files. No Git commit, push or publication was performed.")
    print("Inspect git status and the exact files before committing and pushing.")

def prompt(label, default=None):
    suffix = f" [{default}]" if default else ""
    return input(f"{label}{suffix}: ").strip() or (default or "")

def path_prompt(label):
    """Complete the entire path, including spaces, without shell expansion."""
    if readline is None:
        return prompt(label)
    old = readline.get_completer()
    delimiters = readline.get_completer_delims()
    matches = []
    def complete(value, state):
        nonlocal matches
        if state == 0:
            expanded = os.path.expanduser(value or "")
            matches = []
            for match in sorted(glob.glob(glob.escape(expanded) + "*")):
                display = match
                if value.startswith("~/"):
                    display = "~/" + os.path.relpath(match, Path.home())
                if os.path.isdir(match):
                    display += "/"
                matches.append(display)
        return matches[state] if state < len(matches) else None
    readline.set_completer_delims("")
    readline.set_completer(complete)
    readline.parse_and_bind("tab: complete")
    try:
        return prompt(label)
    finally:
        readline.set_completer(old)
        readline.set_completer_delims(delimiters)

def open_preview(url):
    """Launch the desktop's default browser; always print the URL as fallback."""
    opener = shutil.which("xdg-open")
    if opener:
        try:
            subprocess.Popen([opener, url], stdout=subprocess.DEVNULL,
                             stderr=subprocess.DEVNULL, start_new_session=True)
            return
        except OSError:
            pass
    if not webbrowser.open(url, new=2):
        print("Could not open a browser. Open the URL above manually.")

def interactive():
    print("Trilium Blog Publisher")
    print("Site:", ROOT)
    print("Only explicitly selected files enter the private preview.")
    print("1. Prepare & preview an export")
    print("2. Resume an existing preview")
    print("3. Exit")
    print("4. Prepare a revision of an existing article")
    choice = prompt("Choose", "1")
    if choice == "3":
        return
    if choice == "1":
        source = Path(path_prompt("Path to exported Markdown (Tab to complete)")).expanduser().resolve(strict=True)
        title = prompt("Title", source.stem)
        slug = valid_slug(prompt("URL slug", re.sub(r"[^a-z0-9]+", "-", title.lower()).strip("-")))
        date = prompt("Date", datetime.date.today().isoformat())
        tags = [t.strip() for t in prompt("Tags (comma separated, optional)").split(",") if t.strip()]
        assets = []
        while True:
            asset = path_prompt("Image attachment path (Tab to complete, Enter when done)")
            if not asset:
                break
            assets.append(asset)
        prepare(argparse.Namespace(file=str(source), title=title, slug=slug, date=date, tag=tags, asset=assets))
    elif choice == "4":
        articles = []
        for folder in sorted((ROOT / "content" / "articles").iterdir()):
            if folder.is_symlink() or folder.name in ("test-note", "workflow-test") or not (folder / "index.md").is_file():
                continue
            try:
                meta, _ = json.JSONDecoder().raw_decode((folder / "index.md").read_text().lstrip())
                if not meta.get("draft", False):
                    articles.append((folder.name, meta))
            except (OSError, ValueError):
                continue
        if not articles:
            die("No supported existing articles found.")
        for i, (slug, meta) in enumerate(articles, 1):
            print(f"{i}. {meta.get('title', slug)} ({slug})")
        print("0. Cancel")
        selected = prompt("Choose article number")
        if selected == "0": return
        if not selected.isdigit() or not 1 <= int(selected) <= len(articles):
            die("Invalid selection.")
        slug, meta = articles[int(selected)-1]
        source = path_prompt("Path to revised Markdown export (Tab to complete)")
        assets = []
        while True:
            asset = path_prompt("New image attachment path (Enter when done)")
            if not asset: break
            assets.append(asset)
        prepare(argparse.Namespace(file=source, title=meta.get("title",slug), slug=slug, date=meta["date"], tag=meta.get("tags"), asset=assets, revision=True))
    elif choice == "2":
        previews = []
        for folder in sorted(STAGING.iterdir() if STAGING.is_dir() else [], key=lambda p: p.name):
            slug = folder.name
            if folder.is_symlink() or not re.fullmatch(r"[a-z0-9]+(?:-[a-z0-9]+)*", slug) or slug == "test-note":
                continue
            try:
                receipt = json.loads((folder / "receipt.json").read_text())
                if receipt.get("site", str(ROOT)) != str(ROOT) or receipt.get("slug") != slug:
                    continue
                if not (folder / "public" / "articles" / slug / "index.html").is_file():
                    continue
                existing = ROOT / "content" / "articles" / slug
                base = receipt.get("base_sha256")
                if base is None and existing.exists():
                    continue
                if base is not None and (not existing.is_dir() or digest(existing) != base):
                    continue
                source = (folder / "content" / "articles" / slug / "index.md").read_text()
                meta, _ = json.JSONDecoder().raw_decode(source.lstrip())
                previews.append((slug, meta.get("title", slug)))
            except (OSError, ValueError):
                continue
        if not previews:
            print("No pending private previews found.")
            return
        print("\nSaved private previews:")
        for index, (slug, title) in enumerate(previews, 1):
            print(f"{index}. {title} ({slug})")
        print("0. Cancel")
        while True:
            selection = prompt("Choose preview number")
            if selection == "0":
                return
            if selection.isdigit() and 1 <= int(selection) <= len(previews):
                slug = previews[int(selection) - 1][0]
                break
            print("Please enter one of the listed numbers.")
    else:
        die("Unknown choice.")
    target = STAGING / slug
    receipt = json.loads((target / "receipt.json").read_text())
    if receipt.get("site", str(ROOT)) != str(ROOT):
        die("Preview belongs to a different Hugo site.")
    bundle = target / "content" / "articles" / slug
    if digest(bundle) != receipt["sha256"]:
        die("The prepared source changed; prepare and review it again.")
    page = target / "public" / "articles" / slug / "index.html"
    if not page.is_file():
        die("Rendered preview is missing.")
    class QuietPreviewHandler(http.server.SimpleHTTPRequestHandler):
        def log_message(self, format, *args):
            # Keep browser requests from overwriting interactive prompts.
            pass
    handler = functools.partial(QuietPreviewHandler, directory=str(target / "public"))
    with http.server.ThreadingHTTPServer(("127.0.0.1", 1314), handler) as server:
        thread = threading.Thread(target=server.serve_forever, daemon=True)
        thread.start()
        url = f"http://127.0.0.1:1314/articles/{slug}/"
        print("\nReview the article in your browser:", url)
        print("Review the exact Markdown and attachments here:", bundle)
        open_preview(url)
        try:
            if prompt("After reviewing in the browser, approve this article? (y/N)").lower() != "y":
                print("Preview saved privately. Resume it later with option 2.")
                return
            approve(argparse.Namespace(slug=slug, digest=receipt["sha256"]))
        finally:
            server.shutdown()
            thread.join()
    relative = f"content/articles/{slug}"
    print("\nApproved locally. Nothing has been pushed.")
    if prompt("Stage and review the approved article for a local commit? (y/N)").lower() != "y":
        print("You can commit it later from the repository.")
        return
    def git(*args, **kwargs):
        return subprocess.run(["git", "-C", str(ROOT), *args], check=True, **kwargs)
    if git("diff", "--cached", "--name-only", capture_output=True, text=True).stdout.strip():
        die("There are already staged changes. Commit or unstage those yourself first.")
    if digest(ROOT / relative) != receipt["sha256"]:
        die("The copied article changed; review it again before committing.")
    git("add", "--", relative)
    git("--no-pager", "diff", "--cached", "--", relative)
    print(f"\nConfirm local commit of article: {slug}\nType COMMIT to commit the reviewed files.")
    if prompt("Confirmation (leave blank to cancel)") != "COMMIT":
        print("Commit cancelled. The selected article remains staged for your review.")
        return
    staged = git("diff", "--cached", "--name-only", "-z", capture_output=True).stdout
    names = [name.decode() for name in staged.split(b"\0") if name]
    if not names or any(not name.startswith(relative + "/") for name in names):
        die("Staged files changed; inspect them before committing.")
    if digest(ROOT / relative) != receipt["sha256"]:
        die("The article changed; inspect staged changes before committing.")
    git("commit", "-m", f"{'Update' if receipt.get('base_sha256') else 'Publish'} article: {slug}")
    print("Local commit created. When you are ready to publish, run git push and trigger your GitHub Pages workflow.")

parser=argparse.ArgumentParser(description=__doc__)
commands=parser.add_subparsers(dest="command")
p=commands.add_parser("prepare")
p.add_argument("file"); p.add_argument("--slug",required=True); p.add_argument("--title",required=True)
p.add_argument("--revision",action="store_true"); p.add_argument("--date",default=datetime.date.today().isoformat()); p.add_argument("--tag",action="append"); p.add_argument("--asset",action="append",default=[])
p.set_defaults(func=prepare)
p=commands.add_parser("preview"); p.add_argument("slug"); p.set_defaults(func=preview)
p=commands.add_parser("approve"); p.add_argument("slug"); p.add_argument("--digest",required=True); p.set_defaults(func=approve)
def main():
    args = parser.parse_args()
    if args.command:
        args.func(args)
    else:
        try:
            interactive()
        except (EOFError, KeyboardInterrupt):
            print("\nCancelled. Nothing was published.")
        except (OSError, ValueError, subprocess.CalledProcessError) as exc:
            die(str(exc))

if __name__ == "__main__":
    main()
```

## References

*   [GitHub Pages: creating a site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)
*   [Hugo quick start](https://gohugo.io/getting-started/quick-start/)
*   [PaperMod installation](https://github.com/adityatelange/hugo-PaperMod/wiki/Installation)
*   [Trilium Markdown import and export](https://docs.triliumnotes.org/user-guide/concepts/import-export/markdown)
*   [Trilium Markdown note type and attachments](https://docs.triliumnotes.org/user-guide/note-types/markdown)
*   [Hugo deployment to GitHub Pages](https://gohugo.io/host-and-deploy/deploy-to-github-pages/)
*   [Cloudflare Web Analytics setup](https://developers.cloudflare.com/web-analytics/get-started/)

