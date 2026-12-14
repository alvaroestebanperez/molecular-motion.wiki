# Contribute to Molecular Motion

## Correct a figure

[Search existing issues](https://github.com/alvaroestebanperez/molecular-motion/issues) for the name of the mechanism. In a report, include the public figure link, the affected step, what the drawing shows and what you expected. Cite a source for the proposed correction. If the behaviour depends on a browser, include its name and version.

For a new mechanism, follow the [gallery submission guide](https://github.com/alvaroestebanperez/molecular-motion/wiki/Community-Gallery). A proposal with a reference is enough to start a discussion.

## Improve a guide

The editable pages live in [docs/wiki](https://github.com/alvaroestebanperez/molecular-motion/tree/main/docs/wiki). Open a pull request against the source page. Keep links between guides relative, run any examples you change and describe the result a reader should see. Changes merged into `main` are published by the [wiki workflow](https://github.com/alvaroestebanperez/molecular-motion/blob/main/.github/workflows/wiki.yml).

## Work on the code

Follow the [local setup](https://github.com/alvaroestebanperez/molecular-motion/blob/main/CONTRIBUTING.md#local-development), then run `npm run dev` to reproduce the problem. Add a test that covers the behaviour you are changing and run `npm run check` before submitting a pull request.

| If you are changing… | Inspect |
| --- | --- |
| The meaning of an action | [Core](https://github.com/alvaroestebanperez/molecular-motion/tree/main/packages/core) and [action reference](https://github.com/alvaroestebanperez/molecular-motion/blob/main/docs/actions.md) |
| The placement or shape of an actor | [SVG renderer](https://github.com/alvaroestebanperez/molecular-motion/tree/main/packages/svg) |
| Playback or keyboard interaction | [React player](https://github.com/alvaroestebanperez/molecular-motion/tree/main/packages/react) |
| The website, playground or gallery | [Demo app](https://github.com/alvaroestebanperez/molecular-motion/tree/main/apps/demo) |

For larger changes, review the [language proposals](https://github.com/alvaroestebanperez/molecular-motion/tree/main/docs/rfcs) and [architecture decisions](https://github.com/alvaroestebanperez/molecular-motion/tree/main/docs/adr). The [contribution guide](https://github.com/alvaroestebanperez/molecular-motion/blob/main/CONTRIBUTING.md) explains how to update generated documentation and tests.

<!-- Published from docs/wiki/Contributing.md 749df6aa75e50731b92e07ee2682d5ad039b66406cc77d1b61238dcd6a3ff5ad -->
