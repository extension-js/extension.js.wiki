Below are the plans for each command. Subject to change at any time.

* 🔖 Being considered
* ✅ Implemented
* 🛠 Being implemented

## `create` ✅

Creates an extension from scratch using a default or custom template.

* `--template` accepts custom templates from URLs and local paths. (not yet implemented)

Everything needed to develop a new extension.

## `start` ✅

Runs the extension on a browser with support for auto-reload. Files declared in manifest.json are watched by default, including JavaScript and CSS resources loaded from them.

* `<url>` Providing a GitHub URL kickstarts any extension immediately

## `build` 🛠

Prepares the code with production defaults for the `publish` step. _(In progress)_. Includes common loaders used by webpack to support the multiple modern development options.

## `test` 🔖

Unit test extensions using Jest. Includes useful mocks and polyfills for cross-browser extensions.

## `lint` 🔖

Lints the extension looking for errors and cross-browser incompatibilities (no style changes).

## `format` 🔖

Formats the extension code to match a given code standard (only style changes).

## `eject` 🔖

Detaches the current extension project as a standalone project. Similar to `create-react-app` eject option.

## `publish` 🔖

Everything needed to publish or update a new extension to all popular extension stores.