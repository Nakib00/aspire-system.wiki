# Local Wiki Workflow

This guide explains how to manage the ASPIRE GitHub Wiki from a local checkout using VS Code and Git.

## How the wiki is organized

The wiki is a Git repository separate from the ASPIRE application repository:

- App: `https://github.com/Nakib00/aspire-system.git`
- Wiki: `https://github.com/Nakib00/aspire-system.wiki.git`

Wiki pages are Markdown (`.md`) files. `Home.md` is the wiki landing page. Other Markdown files become pages in the GitHub Wiki. The wiki repository has its own commit history and must be committed and pushed separately from the app.

## One-time setup

Install Git and VS Code, and make sure GitHub authentication is configured so you can push to the repository. You need permission to edit the repository's wiki.

Clone the app repository if you do not already have it:

```shell
git clone https://github.com/Nakib00/aspire-system.git
```

From the app repository directory, clone the wiki beside it:

```shell
git clone https://github.com/Nakib00/aspire-system.wiki.git ../aspire-system.wiki
```

The repository includes an `aspire.code-workspace` file that opens both folders together. Open it in VS Code:

```shell
code aspire.code-workspace
```

If you already cloned the wiki elsewhere, either move it to the sibling location or change the wiki folder path in `aspire.code-workspace`.

## Start each editing session

Pull the latest changes before editing so you start from the current wiki:

```shell
git -C ../aspire-system.wiki pull --rebase
```

Open the **ASPIRE Wiki** folder in the VS Code Explorer and edit its Markdown files. The Source Control view displays the app and wiki as separate repositories. Always check that **ASPIRE Wiki** is selected before staging or committing wiki changes.

## Create a wiki page

1. Add a Markdown file in the wiki folder, for example `Setup-Guide.md`.
2. Write the page using Markdown headings, lists, links, and code fences.
3. Link to it from `Home.md` or another page using the GitHub Wiki page link syntax:

   ```markdown
   [[Setup Guide]]
   ```

   The link text uses the page title/filename with spaces instead of hyphens.
4. Preview the Markdown in VS Code with **Ctrl+Shift+V** (Windows/Linux) or **Cmd+Shift+V** (macOS).

Use descriptive filenames and headings. Keep page names stable when possible because renaming a page may break links to it.

## Update and publish changes

Review the changed files and confirm you are in the wiki repository:

```shell
git -C ../aspire-system.wiki status
```

Stage and commit the wiki pages:

```shell
git -C ../aspire-system.wiki add Home.md Setup-Guide.md
git -C ../aspire-system.wiki commit -m "docs: add setup guide"
```

Replace the example filenames and commit message with the files and summary for your change. To stage all wiki changes instead, use `git -C ../aspire-system.wiki add .` after reviewing `status`.

Publish the commit to GitHub:

```shell
git -C ../aspire-system.wiki push
```

The pushed pages appear under the repository's **Wiki** tab. App changes are not included; commit and push those from the app repository separately.

## Work with other contributors

Pull before starting and push your work when it is ready. If a push is rejected because another contributor pushed first:

```shell
git -C ../aspire-system.wiki pull --rebase
```

Resolve any reported conflicts in VS Code, stage the resolved files, continue the rebase if Git requests it (`git -C ../aspire-system.wiki rebase --continue`), then push again.

Useful checks:

```shell
git -C ../aspire-system.wiki status
git -C ../aspire-system.wiki log --oneline -5
```

If a command reports an authentication or permission error, verify your GitHub sign-in and confirm you have access to edit the wiki. Do not force-push to resolve a rejected update; integrate the latest wiki changes instead.
