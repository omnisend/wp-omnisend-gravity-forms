# AGENTS.md

Guidance for coding agents working in this repository.

## Project Overview

WordPress add-on plugin integrating Gravity Forms with Omnisend via the Gravity Forms Add-On Framework and the core Omnisend plugin's `Omnisend\SDK\V1` PHP SDK.

## Repository Layout

- `omnisend-for-gravity-forms/`: Distributable WordPress plugin directory
  - `class-omnisend-addon-bootstrap.php`: Plugin header and bootstrap
  - `class-omnisendaddon.php`: Main Gravity Forms feed add-on class
  - `images/`, `js/snippet.js`: Admin icons and frontend snippet
  - `readme.txt`: WordPress.org plugin readme and changelog
- `.wordpress-org/`: WordPress.org directory assets
- `.phpcs.xml`: PHPCS ruleset based on WordPress Coding Standards

## Commands

Run from the repository root:

- Install dev dependencies: `composer install`
- Lint PHP: `./vendor/bin/phpcs -s omnisend-for-gravity-forms`
- Auto-fix PHP style: `./vendor/bin/phpcbf omnisend-for-gravity-forms`
- Validate Composer files: `composer validate --strict`

## Conventions and Gotchas

- Maintain PHP 7.4+ and WordPress 4.7+ compatibility.
- `./lint.sh` runs `composer update`, which can modify `composer.lock`. Prefer running `./vendor/bin/phpcs` directly after `composer install`, or revert unintended `composer.lock` changes.
- Always guard calls to the core Omnisend plugin (`Omnisend\SDK\V1\Omnisend`) and Gravity Forms (`GFForms`, `GFAddOn`) so the site does not fatal if either dependency is inactive or disconnected.
- Follow WordPress security practices: sanitize inputs, escape outputs, verify nonces and capabilities.
- Keep changes focused and minimal. Never commit secrets or credentials.
