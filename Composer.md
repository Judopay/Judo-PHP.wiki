Installation of the SDK is implemented via the Composer package manager. Add the judopay package to your composer.json file:
```json
    "require": {
        "judopay/judopay-sdk": "4.0.0"
    }
```
And then execute:
```bash
    $ composer install
```
Make sure you "require" the 'vendor/autoload.php' file, so that the Judopay SDK classes are available within your application.
For more information on getting started with Composer, see [Composer intro](https://getcomposer.org/doc/00-intro.md).