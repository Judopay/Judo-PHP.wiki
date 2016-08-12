## Logging

To help you debug your Judopay integration, you can attach a logger to the SDK. You can use any library that is compatible with the [PSR-3 logging standard](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-3-logger-interface.md). We recommend using [Monolog](https://github.com/Seldaek/monolog) for logging.

For example, to log debug messages to the file 'judopay.log' using Monolog:
```php
	use Monolog\Logger;
	use Monolog\Handler\StreamHandler;
	
	$logger = new Logger('Judopay');
	$logger->pushHandler(new StreamHandler('judopay.log'));
	$judopay = new \Judopay(
		array(
	        'apiToken' => 'your-token,
	        'apiSecret' => 'your-secret',
	        'judoId' => 'your-judo-id,
	        'logger' => $logger
		)
	);
```