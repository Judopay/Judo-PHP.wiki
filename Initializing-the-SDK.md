To start using the SDK, create a new Judopay object with your API credentials:
```php
    $judopay = new \Judopay(
        array(
            'apiToken' => 'your-token,
            'apiSecret' => 'your-secret',
            'judoId' => 'your-judo-id',
            'useProduction' => true
        )
    );
```

After that you are ready to start using our system.