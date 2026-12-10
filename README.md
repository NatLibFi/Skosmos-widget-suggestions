# Skosmos-widget-suggestions

Skosmos plugin for making suggestions for new concepts or alterations to existing concepts.

## How it works

This Suggestions plugin enhances Skosmos vocabulary and concept pages with suggestion forms, which allow users to suggest new concepts or alterations to existing concepts.

- On the vocabulary's front page, the plugin adds a button that opens a dialog for suggesting a new concept to the vocabulary.
- On each concept page, the plugin adds two buttons: one that opens a dialog for suggesting a new concept and one that opens a dialog for suggesting alterations to the current concept.

The widget is built using [Vue 3](https://vuejs.org/) components (see `plugin/components/`). Translations are available in Finnish (`fi`), Swedish (`sv`), English (`en`) and Northern Sami (`se`) and can be found in `plugin/util/translations-*.js`.

Suggestions are submitted as GitHub issues through the [`plugin/gh_prx.php`](plugin/gh_prx.php) proxy, which is configured with a GitHub token and the target repository endpoint.

## Installation

1. Add the contents of the `plugin/` directory into the Skosmos plugin directory, e.g. `plugins/suggestions`.
2. Copy [`suggestion-secret.php.example`](suggestion-secret.php.example) to `/etc/.suggestion-secret.php` and fill in the GitHub token and issue endpoint.
3. Enable the `suggestions` plugin in Skosmos configuration.

## YSO meeting dates

The YSO submission deadline and vocabulary meeting date shown in the new-concept form are hardcoded in [`plugin/util/meeting-dates.js`](plugin/util/meeting-dates.js) (in `yyyy-mm-dd` format). They need to be updated after each YSO meeting.

## Running tests

Tests are written with [Cypress](https://www.cypress.io/) (see `tests/cypress/`). They run against a local [Skosmos](https://github.com/NatLibFi/Skosmos) Docker container that is configured with [`tests/testconfig.ttl`](tests/testconfig.ttl) and the plugin from the `plugin/` directory.

1. Install the dependencies:

   ```sh
   npm install
   ```

2. Start the Skosmos test container (listens on [http://localhost:9090](http://localhost:9090)):

   ```sh
   ./tests/start_container.sh
   ```

3. Run the tests:

   ```sh
   npx cypress run          # headless
   npx cypress open         # interactive runner
   ```

## Additionally

Pollutes the global namespace with `SUGGESTION_PLUGIN` (and registers the `suggestionCallback` function on `window`).
