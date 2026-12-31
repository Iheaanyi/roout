+++
title = "Building a Blog with Hugo and PaperMod:"
date = "2026-12-31"
draft = false
tags = ["blog", "hugo", "PaperMod", "gitpages"]
categories = ["Wiki"]
description = "Building a Blog with Hugo and PaperMod: From Local Setup to GitHub Pages."
+++


# Building a Blog with Hugo and PaperMod: From Local Setup to GitHub Pages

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

This directory