## Storybook
[Storybook](https://storybook.js.org/) is an open source tool for developing UI components in isolation for React. It makes building UIs organized and efficient.

To view the Storybook locally:

- Run `yarn storybook` in the `frontend/` dir
- Visit http://localhost:6006

## Chromatic
[Chromatic](https://www.chromatic.com/) is a web-based tool for Storybook that helps speed UI
component development. It provides regression testing and review. It also allows for publication
of the Storybook.

Changes to the Storybook are sent to Chromatic when changes to the frontend source are push to a
any branch. The changes are automatically accepted on merge to `main`.

View the [SimpleReport Storybook](https://main--60a556a7c807cc0039ec6786.chromatic.com/)