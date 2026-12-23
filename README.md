site-commons
============

A theme for Spine websites based on Hugo engine.

It provides:
- reusable layouts and partials;
- custom shortcodes for documentation-heavy content;
- shared styling and UI components used across Spine web projects.

## Prerequisites

1. [Go][go] `1.27.3` or newer.
2. [Hugo Extended][hugo-quick-start] in version `v0.169.0` or higher.
3. [Dart Sass][dart-sass], which Hugo uses to compile the theme styles.
   On macOS, install it with `brew install sass/sass/sass`.
   When Hugo finds it, `hugo env` lists `github.com/sass/dart-sass/...` versions.
4. [Node.js][nodejs] `22.22.3+`, `24.15.0+`, or `26` and newer, which Hugo uses to run PostCSS.

## Installation

1. Initialize your Hugo website as the Hugo Module:

    ```bash
    hugo mod init github.com/SpineEventEngine/<repo-name>
    ```

2. Add this theme import to your `hugo.toml` configuration file:

    ```toml
    [module]
      [[module.imports]]
        path = 'github.com/SpineEventEngine/site-commons'
    ```

3. Install the [npm dependencies](#npm-dependencies) of the theme.

## Theme updates

1. Get theme updates:

    ```bash
    hugo mod get -u github.com/SpineEventEngine/site-commons
    ```

2. Update the [npm dependencies](#npm-dependencies).

3. Commit and push changes from `go.mod`, `go.sum`, and the npm files.

## npm dependencies

The theme declares the npm packages it needs in [`package.hugo.json`](package.hugo.json).
To bring them to a website, run these commands next to its `go.mod`:

```bash
hugo mod npm pack
npm install
```

The first command writes the packages to `packages/hugoautogen` and adds this directory
to the `workspaces` of the website's `package.json`. Commit `packages/hugoautogen`,
`package.json`, and `package-lock.json`.

Do not list the packages of the theme in the `package.json` of the website: its own entries
take precedence, so the versions from the theme would be ignored.

## Usage

Use the theme as the base for the site templates and content rendering.

See the [guide](_reference/index.md) for all theme components and examples.

## Development

When editing this theme:
- keep components and shortcodes reusable;
- keep the styles free of Dart Sass deprecations; the build hides those in SCSS partials,
  see [`stylesheet.html`](layouts/_partials/theme/head/stylesheet.html) for how to show them;
- keep [`package.hugo.json`](package.hugo.json) in sync with the plugins used in
  [`postcss.config.js`](assets/postcss.config.js);
- update the [guide](_reference/index.md) when adding or changing components.

[go]: https://go.dev/doc/install
[dart-sass]: https://gohugo.io/functions/css/sass/#dart-sass
[nodejs]: https://nodejs.org/en/download
[hugo-quick-start]: https://gohugo.io/getting-started/quick-start/#step-1-install-hugo
