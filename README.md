# Omnisend for Gravity Forms Add-On

WordPress add-on plugin that connects Gravity Forms submissions to [Omnisend](https://www.omnisend.com/) so form contacts can be synced for email and SMS marketing.

WordPress.org plugin: https://wordpress.org/plugins/omnisend-for-gravity-forms-add-on/

## Requirements

- WordPress 4.7 or later
- PHP 7.4 or later
- [Gravity Forms](https://www.gravityforms.com/)
- [Omnisend](https://wordpress.org/plugins/omnisend/) plugin (installed, active, and connected)

## Repository Structure

- `omnisend-for-gravity-forms/`: Distributable plugin source
  - `class-omnisend-addon-bootstrap.php`: Plugin header and bootstrap
  - `class-omnisendaddon.php`: Gravity Forms Add-On Framework implementation (`GFFeedAddOn`)
  - `images/`, `js/`: Admin icons and frontend snippet
  - `readme.txt`: WordPress.org plugin readme and changelog
- `.wordpress-org/`: WordPress.org directory assets

For Gravity Forms Add-On Framework details, see the [Gravity Forms developer documentation](https://docs.gravityforms.com/category/developers/php-api/add-on-framework/).

## Development

### PHP Linting

PHP code follows [WordPress Coding Standards](https://github.com/WordPress/WordPress-Coding-Standards) configured in `.phpcs.xml`.

```shell
composer install
./vendor/bin/phpcs -s omnisend-for-gravity-forms
```

To auto-fix coding standard issues:

```shell
./vendor/bin/phpcbf omnisend-for-gravity-forms
```

You can also run `./lint.sh check` or `./lint.sh fix`.

## License

GPLv3 or later. See `omnisend-for-gravity-forms/readme.txt` for details.
