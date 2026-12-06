# create-igra

Create an IGRAjs project without globally installing the CLI:

```bash
npm create igra@next
npm create igra@next my-art -- --language ts --template audio --install
npm create igra@next my-art -- --language js --template default --no-install
npm create igra@next my-art -- --ide vscode
```

Until a stable release is published, select the prerelease explicitly with
`npm create igra@next`. Flags after `--` are forwarded to IGRA. Without a project name,
the initializer prompts in an interactive terminal.

Project creation adds `AGENTS.md` with IGRA-specific guidance. `--ide` accepts
`vscode`, `cursor`, `windsurf`, `jetbrains`, or `none`. When omitted, the
initializer uses a recognizable integrated terminal, otherwise asks in an
interactive terminal. In non-interactive runs without a detectable IDE, it
adds no editor-specific files. The VS Code, Cursor, and Windsurf options share
VS Code-style launch configurations; JetBrains uses npm run configurations.

The initializer reuses `@igrajs/cli`'s project generator, including empty
destination directories, language selection, and the `default`, `audio`,
`body`, and `audio-body` sketch templates. Templates are fetched from GitHub.
For adding sketches to an existing project, run `igra create sketch my-sketch`
with the global CLI installed.

## Publishing

Publish `@igrajs/cli` before this package, and publish `@igrajs/core` before
creating projects. This package is only an npm initializer adapter, not another
framework runtime package.

The project scaffold and IDE templates must also be published to the configured
GitHub template source before the released initializer can retrieve them.
