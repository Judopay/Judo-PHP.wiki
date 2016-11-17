Before you make a payment please check if your [SDK is initialized](Initializing-the-SDK)

##### Create a payment
To make a new payment with full wallet details that you received from mobile app:
```php
    $payment = $judopay->getModel('AndroidPayment');
    $payment->setAttributeValues(
    array(
        "wallet"                => array(
            "encryptedMessage"    => 'message',
            "environment"         => 1,
            "ephemeralPublicKey"  => 'ephemeralPublicKey',
            "googleTransactionId" => "transactionId",
            "instrumentDetails"   => "details",
            "instrumentType"      => "VISA",
            "publicKey"           => 'publicKey',
            "tag"                 => 'tag',
            "version"             => 1,
        ),
        "yourConsumerReference" => "12345",
        'yourPaymentReference'  => "12345",
        "amount"                => 1.01,
        "currency"              => "GBP",
        "clientDetails"         => array(
            "key"                 => "someKey",
            "value"               => "somevalue",
            "OS"                  => "Android v1.0.2",
            "DeviceModel"         => "someOldPhone",
            "CultureLocale"       => "GB",
            "Serial"              => null,
            "SslPinningEnabled"   => false,
            "IsRoaming"           => false,
            "NetworkName"         => null,
            "Rooted"              => false,
            "KDeviceId"           => "someId",
            "VDeviceId"           => "someId",
        ),
        "judoId" => "your_judo_id"
    ));
```
**Note:** Please make sure that you are using a unique Consumer Reference for each different consumer, and a unique Payment Reference for each transaction.

##### Check the payment result
And after that you need to send the request to the API. Your code will look like that:
```php
    $response = $payment->create();
    if ($response['result'] === 'Success') {
        echo 'Payment succesful';
    } else {
        echo 'There were some problems while processing your payment';
    }
```
If the payment is successful, you'll receive a response array like this:
```php
Array
(
    [receiptId] => xxxxxxx
    [yourPaymentReference] => xxxxxxxxxxxxxxxxxxxxxx
    [type] => Payment
    [createdAt] => 2016-08-15T12:52:22.5536+01:00
    [result] => Success
    [message] => AuthCode: xxxxxx
    [judoId] => xxxxxxxxxxx
    [merchantName] => xxxxx
    [appearsOnStatementAs] => xxxxxxx    
    [originalAmount] => 1.01
    [netAmount] => 1.01
    [amount] => 1.01
    [currency] => GBP
    [cardDetails] => Array
        (
            [cardLastfour] => 3436
            [endDate] => 1216
            [cardToken] => xxxxxxxxxxxxxxx
            [cardType] => 1
        )
    [consumer] => Array
        (
            [consumerToken] => xxxxxxxxxxxx
            [yourConsumerReference] => xxxxxxxxxxxx
        )
    [walletType]: 2
)
```
**It is also important to handle different exceptions in your code. See our [Error handling section](Error-handling).**