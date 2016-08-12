Installation of the SDK is implemented via the Composer package manager. Add the judopay package to your composer.json file:
```json
    "require": {
        "judopay/judopay-sdk": "~2.0"
    }
```
And then execute:
```bash
    $ composer install
```
Make sure you require the 'vendor/autoload.php' file, so that the Judopay SDK classes are available to your application.
For more information on getting started with Composer, see [Composer intro](https://getcomposer.org/doc/00-intro.md).

After that to start using the SDK, create a new Judopay object with your API credentials:
```php
    $judopay = new \Judopay(
        array(
            'apiToken' => 'your-token,
            'apiSecret' => 'your-secret',
            'judoId' => 'your-judo-id'
        )
    );
```

After that you are ready to start using our system.