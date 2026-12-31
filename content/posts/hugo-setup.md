+++
title = "Building a Blog with Hugo and PaperMod"
date = "2026-12-31"
draft = false
tags = ["blog", "hugo", "PaperMod", "gitpages"]
categories = ["Wiki"]
description = "Building a Blog with Hugo and PaperMod: From Local Setup to GitHub Pages."
+++


# Building a Blog with Hugo and PaperMod
### From Local Setup to GitHub Pages


If you've ever considered starting a blog, you've probably come across platforms such as WordPress, Medium or Substack. They make publishing relatively straightforward, but they also come with varying degrees of platform dependency and limitations.

There is another approach worth exploring: building your own static website.

That's where Hugo comes in.

Hugo is a static site generator. Rather than requiring a database and a server-side application to generate pages every time someone visits your website, Hugo generates the pages beforehand. You write your content, Hugo converts it into HTML, CSS and other necessary files, and those files can be hosted on a static hosting platform.

In this tutorial, we'll build a blog using Hugo and the PaperMod theme, then deploy it to GitHub Pages.

We'll go through the process from installing Hugo on Ubuntu to publishing the finished website. I'll also explain why we're making certain decisions and highlight some problems you might encounter along the way.

You don't need to be a web developer to follow along. Some familiarity with the Linux terminal and Git will help, but I'll explain the important commands as we go.

## 1. Understanding what we're building

Before installing anything, it helps to understand the different components involved.

We'll use four main technologies:

**Hugo:** The static site generator. It takes your Markdown content and configuration and generates the website.

**PaperMod:** A Hugo theme that provides the website's appearance and layout. Instead of designing everything from scratch, we'll use an existing theme.

**Git and GitHub:** Git tracks changes to our website's source files, while GitHub stores the repository online.

**GitHub Pages and GitHub Actions:** GitHub Pages hosts the generated website, while GitHub Actions automatically builds and deploys it whenever we push changes to our repository.

The process looks like this:

1. Write articles in Markdown.
2. Hugo generates the website.
3. Git tracks the changes.
4. Push the project to GitHub.
5. GitHub Actions builds the website.
6. GitHub Pages publishes the generated files.

The important distinction is that GitHub stores our website's source code, while GitHub Pages serves the website generated from that source code.

We won't need to manage a web server, configure Apache or Nginx, or maintain a database.

## 2. Prepare your Ubuntu environment

I'll be using Ubuntu for this walkthrough.

First, update your package information:

```bash
sudo apt update
```

Install Git:

```bash
sudo apt install git -y
```

Verify the installation:

```bash
git --version
```

### Install Hugo

Hugo is the application responsible for generating the website.

On Ubuntu, one installation option is Snap:

```bash
sudo snap install hugo
```

Verify that Hugo is installed:

```bash
hugo version
```

You should see output containing the Hugo version and build information.

One thing worth paying attention to is the Hugo version.

Hugo is actively developed, and configuration options and theme compatibility can change between releases. If you're following a tutorial, using a different version from the one used by the author can occasionally produce unexpected errors.

For this tutorial, we'll use Hugo 0.173.2, which is the version used when building the example website.

You can install or inspect other releases through the official Hugo installation documentation.

## 3. Create a new Hugo project

Now that Hugo is installed, let's create our website.

Choose a suitable directory for your projects. I'll use my home directory.

```bash
cd ~
```

Create the site:

```bash
hugo new site roout
```

This creates a directory named `roout` containing Hugo's initial project structure.

Move into it:

```bash
cd roout
```

Inspect the directory:

```bash
ls -la
```

You'll notice several directories and a configuration file.

Some of the important directories are:

| Directory | Purpose |
|---|---|
| `archetypes/` | Templates used when creating new content |
| `assets/` | Files Hugo processes, such as custom CSS |
| `content/` | Your articles and pages |
| `data/` | Data files used by templates |
| `layouts/` | Custom website templates |
| `static/` | Static files copied directly into the generated website |
| `themes/` | Installed Hugo themes |

You'll also find `hugo.toml`.

This is the main configuration file. It controls important site settings such as the website title, URL, theme and other options.

Don't worry about understanding every directory immediately. For now, the most important ones are `content/`, `themes/` and `hugo.toml`.

## 4. Install the PaperMod theme

Hugo doesn't dictate how your website should look. That's the job of a theme.

There are many Hugo themes available, but we'll use PaperMod.

PaperMod is a minimalist theme suitable for blogs, documentation and personal publishing. It provides features such as post listings, navigation, dark mode and responsive layouts without requiring us to build these features ourselves.

### Why use a Git submodule?

There are different ways to install a Hugo theme.

You could download its ZIP file and extract it into your themes directory. You could also clone the theme directly.

However, we'll use Git submodules.

A Git submodule allows us to include another Git repository inside our project while retaining its connection to the original repository.

This is useful because PaperMod is maintained separately from our website. We can use the theme without having to copy its entire source code into our own repository.

From the root of your Hugo project, run:

```bash
git init
```

Now install PaperMod:

```bash
git submodule add https://github.com/adityatelange/hugo-PaperMod.git themes/PaperMod
```

Allow Git to initialise the submodule:

```bash
git submodule update --init --recursive
```

Check the themes directory:

```bash
ls themes/
```

You should see:

```text
PaperMod
```

### An important note about submodules

Because PaperMod is a separate repository, Git does not automatically include all its files in your project repository.

Instead, Git tracks a reference to a particular commit of the theme.

This is useful because it allows you to control which version of the theme your website uses. However, it also means you must remember the submodule when cloning your project onto another computer.

For example:

```bash
git clone --recurse-submodules https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

If you've already cloned the repository without its submodules, you can initialise them with:

```bash
git submodule update --init --recursive
```

This becomes particularly important when GitHub Actions builds your website. We'll account for that in our deployment workflow.

## 5. Configure Hugo

Let's configure the website.

Open the configuration file:

```bash
nano hugo.toml
```

Replace its contents with:

```toml
baseURL = "https://YOUR_USERNAME.github.io/YOUR_REPOSITORY/"
locale = "en-us"
title = "My Blog"
theme = "PaperMod"
enableRobotsTXT = true

[params]
  description = "A place for my notes, articles and reflections."
  author = "Your Name"
  defaultTheme = "auto"
  ShowReadingTime = true
  ShowShareButtons = false
  ShowPostNavLinks = true
  ShowBreadCrumbs = true
  ShowCodeCopyButtons = true
  ShowToc = true
  TocOpen = false

[menu]
  [[menu.main]]
    name = "Home"
    url = "/"
    weight = 1

  [[menu.main]]
    name = "Posts"
    url = "/posts/"
    weight = 2

  [[menu.main]]
    name = "About"
    url = "/about/"
    weight = 3

[pagination]
  pagerSize = 10
```

Replace the following placeholders:

- `YOUR_USERNAME` with your GitHub username.
- `YOUR_REPOSITORY` with the name of your repository.
- `My Blog` with your preferred website title.
- `Your Name` with your name.

### Understanding GitHub Pages URLs

There are two common types of GitHub Pages websites, and understanding the difference is important before configuring `baseURL`.

**Project website**

This is associated with an ordinary repository, such as `myblog`.

Its address follows this structure:

```text
https://YOUR_USERNAME.github.io/YOUR_REPOSITORY/
```

For example:

```text
https://exampleuser.github.io/myblog/
```

**User website**

This is associated with a repository named exactly:

```text
YOUR_USERNAME.github.io
```

Its address is:

```text
https://YOUR_USERNAME.github.io/
```

Notice that there is no repository name after `.io`.

For this tutorial, we're creating a project website. That's why our `baseURL` includes the repository name.

If you choose to create a user website instead, adjust your `baseURL` accordingly.

The distinction matters because Hugo uses this value when generating links to your pages, stylesheets and other assets. An incorrect base URL can result in a website that loads but has broken navigation or styling.

### Understanding the configuration

**locale**

This specifies the site's locale. Here we're using American English.

**theme**

This tells Hugo which installed theme to use. Since we installed PaperMod into `themes/PaperMod`, we specify `PaperMod`.

**params**

This section contains theme parameters. These options control features such as reading time, the theme toggle and table of contents.

You can explore additional PaperMod options later. For now, keep the configuration relatively simple.

### A small TOML warning

Be careful when editing this file.

TOML uses named sections, and you should not define the same section twice at the same level.

For example, don't create two separate `[params]` sections. If you need additional settings, add them to the existing section or use a valid nested section.

Also, make sure every configuration option is placed in the correct section. A setting such as `enableRobotsTXT` belongs at the root level, not inside `[markup.highlight]` or another nested section.

If Hugo reports a configuration parsing error, check the line number in the error message first.

Save the file and exit.

## 6. Create your first article

Now let's create some content.

Hugo supports Markdown, which is a lightweight way of formatting text.

You don't need a complicated editor to write articles. A simple text editor is enough.

Create your first article:

```bash
hugo new content content/posts/my-first-post.md
```

Open it:

```bash
nano content/posts/my-first-post.md
```

You'll see something similar to:

```toml
+++
date = '2026-12-31T10:00:00+01:00'
draft = true
title = 'My First Post'
+++
```

This section is called front matter.

Front matter contains metadata about the article. It tells Hugo the article's title, publication date, draft status and other information.

Let's replace the content with:

```toml
+++
title = "My First Post"
date = "2026-12-31"
draft = true
description = "My first article using Hugo and PaperMod."
tags = ["Hugo", "Blogging"]
categories = ["General"]
+++

# Introduction

Welcome to my blog!

This is my first article using Hugo and PaperMod.

I'm using this space to document my thoughts, experiences and things I'm learning.

## Why I started this blog

There are many things worth learning and documenting. This blog will be a place to share some of them.
```

Notice that the front matter ends with `+++`. Everything below it is the article itself.

A few Markdown basics:

```markdown
# Main heading

## Subheading

This is **bold text**.

This is *italic text*.

[Visit Hugo](https://gohugo.io)

- First item
- Second item
- Third item
```

You can use these formatting options to structure your articles.

### Understanding drafts

One important setting is:

```toml
draft = true
```

This means the article is a draft.

Hugo will not include it in a normal production build.

That's useful because you can write articles without accidentally publishing unfinished work.

When you're ready to publish an article, change it to:

```toml
draft = false
```

You can also remove the draft field, but explicitly setting it to `false` makes your intention clear.

## 7. Preview the website locally

Before publishing anything, let's see what we've built.

Run:

```bash
hugo server -D
```

The `-D` flag tells Hugo to include draft content in the local preview.

You should see output indicating that the development server is running, usually at:

```text
http://localhost:1313/
```

Open that address in your browser.

You should now see your PaperMod website and your first article.

### Why use `hugo server -D`?

This is an important distinction.

When you run:

```bash
hugo server
```

Hugo normally excludes draft articles.

When you run:

```bash
hugo server -D
```

Hugo includes them.

This makes it possible to preview unfinished articles without publishing them.

The development server also watches your files for changes. When you edit your content or configuration, Hugo rebuilds the preview automatically.

You don't have to stop and restart the server after every change.

### What if the website doesn't look right?

If the website loads but doesn't look like PaperMod, check the following:

1. Is the theme installed in `themes/PaperMod`?
2. Does your configuration contain `theme = "PaperMod"`?
3. Did you initialise the Git submodule?
4. Are you running Hugo from the root of your project?

A common mistake is installing the theme into a directory that doesn't match the name specified in the configuration.

For example, if the directory is `themes/papermod` but the configuration says `theme = "PaperMod"`, the difference in capitalisation may cause problems on Linux.

Linux filesystems are generally case-sensitive.

Also check the terminal for Hugo errors rather than assuming every problem is a browser issue.

## 8. Prepare the project for GitHub

Now that the website works locally, we need to prepare it for version control.

First, stop the Hugo server by pressing:

```text
Ctrl + C
```

Create a `.gitignore` file:

```bash
nano .gitignore
```

Add:

```gitignore
/public/
/resources/_gen/
/.hugo_build.lock
.DS_Store
Thumbs.db
```

Save the file.

### Why ignore the public directory?

When Hugo builds your website, it generates the finished website inside a directory called `public/`.

This directory contains the HTML, CSS, JavaScript, images and other files required to serve the website.

We don't need to commit these generated files to our source repository because GitHub Actions will generate them during deployment.

We want GitHub to store our source files, not unnecessary copies of generated output.

If you have already committed files from `public/`, you may need to remove them from Git's tracking:

```bash
git rm -r --cached public/
```

Only run that command if `public/` is already tracked by Git.

### Check the project structure

Your project should now look approximately like this:

```text
roout/
├── archetypes/
├── assets/
├── content/
│   └── posts/
│       └── my-first-post.md
├── data/
├── layouts/
├── static/
├── themes/
│   └── PaperMod/
├── .gitignore
├── .gitmodules
└── hugo.toml
```

Some directories may be empty. That's normal.

## 9. Create a GitHub repository

Now let's move to GitHub.

Sign in to GitHub and create a new repository.

For this tutorial, let's call it:

```text
myblog
```

You can choose any name you prefer.

Make the repository public if you're using a GitHub plan that requires a public repository for free GitHub Pages hosting.

Do not initialise the repository with a README, `.gitignore` or licence if you already have those files locally. We'll push our existing project into the new repository.

Once the repository has been created, copy its HTTPS URL.

It should look something like:

```text
https://github.com/YOUR_USERNAME/myblog.git
```

Return to your terminal.

Make sure you're still inside your Hugo project directory:

```bash
cd ~/roout
```

Configure Git identity if you haven't already:

```bash
git config --global user.name "Your Name"
git config --global user.email "YOUR_EMAIL"
```

Add the GitHub repository as the remote:

```bash
git remote add origin https://github.com/YOUR_USERNAME/myblog.git
```

Check that it was added:

```bash
git remote -v
```

Now stage your project files:

```bash
git add .
```

Create your first commit:

```bash
git commit -m "Initial Hugo PaperMod website"
```

Rename the main branch to `main`:

```bash
git branch -M main
```

Push the project:

```bash
git push -u origin main
```

Your Hugo source project should now be available on GitHub.

### A note about Git authentication

GitHub no longer supports normal account passwords for Git operations over HTTPS.

If Git requests a password, use an appropriate authentication method such as a personal access token or GitHub CLI authentication.

You can also configure SSH authentication.

Don't share authentication tokens or passwords in terminal screenshots or public repositories.

## 10. Configure GitHub Pages

We now have our source code on GitHub. The next task is to publish the generated website.

Open your repository on GitHub.

Navigate to:

```text
Settings → Pages
```

Under the Build and deployment section, locate Source.

Change it to:

```text
GitHub Actions
```

This tells GitHub Pages that our website will be built and deployed through a GitHub Actions workflow.

Why are we using GitHub Actions?

We could generate the website locally and manually upload the files in `public/`.

However, that would mean repeating the process every time we publish an article.

GitHub Actions automates this.

Whenever we push changes to the `main` branch, GitHub can automatically:

1. Retrieve our repository.
2. Install Hugo.
3. Retrieve the PaperMod submodule.
4. Build the website.
5. Upload the generated files.
6. Deploy the website to GitHub Pages.

That's the workflow we're going to create.

## 11. Create the GitHub Actions deployment workflow

Return to your project directory.

Create the workflow directory:

```bash
mkdir -p .github/workflows
```

Create the workflow file:

```bash
nano .github/workflows/hugo.yaml
```

Paste the following:

```yaml
name: Deploy Hugo site to GitHub Pages

on:
  push:
    branches:
      - main

  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

defaults:
  run:
    shell: bash

jobs:
  build:
    runs-on: ubuntu-latest

    env:
      HUGO_VERSION: 0.173.2

    steps:
      - name: Install Hugo
        run: |
          wget -O "${RUNNER_TEMP}/hugo.tar.gz" \
            "https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_extended_${HUGO_VERSION}_linux-amd64.tar.gz"

          tar -xzf "${RUNNER_TEMP}/hugo.tar.gz" \
            -C "${RUNNER_TEMP}" hugo

          sudo install "${RUNNER_TEMP}/hugo" /usr/local/bin/hugo

          hugo version

      - name: Checkout repository
        uses: actions/checkout@v6
        with:
          submodules: recursive
          fetch-depth: 0

      - name: Configure GitHub Pages
        id: pages
        uses: actions/configure-pages@v6

      - name: Build with Hugo
        env:
          HUGO_ENVIRONMENT: production
          HUGO_ENV: production
        run: |
          hugo \
            --gc \
            --minify \
            --baseURL "${{ steps.pages.outputs.base_url }}/"

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v4
        with:
          path: ./public

  deploy:
    runs-on: ubuntu-latest
    needs: build

    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}

    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

Save and exit.

### Why pin the versions?

Notice that we've specified Hugo 0.173.2 and explicit major versions for the GitHub Actions.

This is intentional.

If we simply install the latest Hugo release every time the workflow runs, a future release could introduce a configuration or compatibility change that breaks a previously working website.

Specifying the Hugo version makes our builds more predictable.

The GitHub Actions references also specify versions rather than using an unpinned `latest` reference. For more stringent supply-chain security, production workflows can pin actions to their full commit SHAs and update those references deliberately.

For a learning project, explicit version references provide a practical starting point.

### Understanding the workflow

Let's break down what we've just created.

**Install Hugo**

```yaml
- name: Install Hugo
```

GitHub Actions runs our workflow on a temporary Ubuntu machine.

That machine needs Hugo installed before it can build our website.

We're downloading the extended Hugo release and installing the Hugo executable.

**Checkout repository**

```yaml
uses: actions/checkout@v6
with:
  submodules: recursive
```

This retrieves our project from GitHub.

The `submodules: recursive` setting is especially important.

Remember that PaperMod is installed as a Git submodule. Without retrieving the submodule, the GitHub Actions runner may not have the theme files needed to build the website.

This is one of the easiest things to overlook when deploying a Hugo site.

**Configure GitHub Pages**

```yaml
uses: actions/configure-pages@v6
```

This prepares the GitHub Pages deployment environment and provides information about the website's publishing URL.

**Build with Hugo**

```yaml
hugo \
  --gc \
  --minify \
  --baseURL "${{ steps.pages.outputs.base_url }}/"
```

This is where Hugo generates the website.

The flags mean:

- `--gc`: Removes unused cache files.
- `--minify`: Reduces the size of generated HTML, CSS and other supported files.
- `--baseURL`: Sets the correct website URL for the deployment.

Notice that we're obtaining the base URL from GitHub Pages rather than hardcoding it into the workflow.

This is particularly useful because GitHub Pages supports both project websites and user websites.

**Upload artifact**

```yaml
uses: actions/upload-pages-artifact@v4
```

This uploads the generated `public/` directory as a deployment artifact.

**Deploy**

```yaml
uses: actions/deploy-pages@v4
```

This publishes the uploaded artifact to GitHub Pages.

The build and deployment are separate jobs. The deployment job waits for the build job to finish successfully.

## 12. Commit and push the workflow

We've created a new file, but GitHub doesn't know about it yet.

Stage the changes:

```bash
git add .
```

Commit:

```bash
git commit -m "Add GitHub Pages deployment workflow"
```

Push:

```bash
git push origin main
```

This push should trigger the workflow automatically.

## 13. Monitor the GitHub Actions workflow

Open your GitHub repository.

Select:

```text
Actions
```

You should see a workflow called:

```text
Deploy Hugo site to GitHub Pages
```

Click it to inspect the execution.

A successful deployment should show both jobs completing:

- Build
- Deploy

The final status should be green.

### What if the workflow stays at "Waiting for a runner to pick up this job"?

I encountered this issue during the setup.

GitHub Actions displayed:

```text
Waiting for a runner to pick up this job...
```

The workflow was not necessarily broken. GitHub had not yet assigned a runner to execute it.

In my case, the repository was public, Actions was enabled, and other workflows had previously run successfully on the account. The job eventually started.

If you encounter this:

1. Check whether GitHub Actions is enabled for the repository.
2. Confirm that the workflow is valid.
3. Check whether GitHub is reporting an Actions service issue.
4. Give the queued job some time.
5. If it remains stuck, inspect the repository's Actions settings and GitHub's service status.

Don't immediately rewrite a working workflow simply because a runner has not been assigned.

## 14. Visit your live website

Once the workflow succeeds, return to your repository.

Navigate to:

```text
Settings → Pages
```

GitHub should display the published website address.

For a project repository, it will usually look like:

```text
https://YOUR_USERNAME.github.io/YOUR_REPOSITORY/
```

Open the address.

Congratulations! Your Hugo website is now live.

You have successfully:

- Installed Hugo.
- Created a new website.
- Installed PaperMod.
- Configured the theme.
- Written your first article.
- Previewed the website locally.
- Created a GitHub repository.
- Configured GitHub Pages.
- Automated deployment with GitHub Actions.

## 15. Troubleshooting: When the local site works but the live site doesn't

This deserves its own section because it's easy to assume that if something works locally, it should work online.

That isn't always the case.

Here are a few issues worth checking.

### Problem 1: Your article appears locally but not on GitHub Pages

This is one of the most common mistakes.

Suppose you run:

```bash
hugo server -D
```

Your article appears correctly.

You push the project to GitHub, the workflow succeeds, but the article doesn't appear on the live website.

Check the article's front matter.

You may have:

```toml
draft = true
```

Remember that the `-D` flag includes drafts during local development.

The production build does not include drafts by default.

To publish the article, change it to:

```toml
draft = false
```

Also check that its publication date isn't in the future.

This was the issue I encountered while publishing my first article. The local preview displayed the content, but the production website didn't.

The important lesson is that a successful build doesn't necessarily mean every article has been published. Hugo can successfully build a website while excluding draft content.

### Problem 2: The website loads, but the theme or styling is missing

Check that the GitHub Actions workflow retrieves the PaperMod submodule.

Your checkout step should contain:

```yaml
with:
  submodules: recursive
```

Also verify that the theme directory is named exactly:

```text
themes/PaperMod
```

And that your configuration says:

```toml
theme = "PaperMod"
```

### Problem 3: Your website works locally but links or assets are broken online

Check your base URL.

A project website has a different URL structure from a user website.

For example:

```text
https://exampleuser.github.io/myblog/
```

The repository name is part of the URL.

The workflow in this tutorial uses the URL supplied by GitHub Pages when building the site, which helps avoid common base URL mistakes.

### Problem 4: Hugo reports a configuration error

Check `hugo.toml`.

Some common causes include:

- Defining the same TOML section twice.
- Leaving a configuration value incomplete.
- Placing a root-level setting inside another section.
- Using an obsolete configuration option.
- Making a spelling or capitalisation mistake.

When Hugo displays an error with a line number, start there.

Also check your installed Hugo version against the version used by your deployment workflow.

### Problem 5: The workflow succeeds, but the website still shows old content

Check the latest workflow run.

Make sure it corresponds to the commit containing your latest changes.

Then verify that the deployment job completed successfully.

Also confirm that GitHub Pages is configured to use GitHub Actions as its publishing source.

A successful local build and a successful GitHub Actions build are separate things. Both need to be checked.

## Conclusion

Building a blog with Hugo and PaperMod is a good way to take control of your publishing platform without having to build a website from scratch.

The combination is relatively simple:

Hugo handles content generation, PaperMod handles presentation, Git tracks your work, and GitHub Actions automates deployment to GitHub Pages.

Once the initial setup is complete, publishing becomes straightforward.

You write an article in Markdown, mark it as ready for publication, commit your changes and push them to GitHub.

GitHub Actions takes care of the rest.

And perhaps that's the best part: you can concentrate on writing rather than maintaining the infrastructure behind your website.

Happy writing!
