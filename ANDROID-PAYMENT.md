Before you make a payment please check if your [SDK is initialized](Initializing-the-SDK)

##### Create a payment
To make a new payment with full card details:
```php
    $payment = $judopay->getModel('AndroidPayment');
    $js = '{"wallet":{"encryptedMessage":"message","environment":1,"ephemeralPublicKey":"ephemeralPublicKey","googleTransactionId":"googleTransactionId","instrumentDetails":"details","instrumentType":"VISA","publicKey":"publicKey","tag":"tag","version":1},"amount":1.01,"currency":"GBP","judoId":"your_judo_id","yourConsumerReference":"12345","uniqueRequest":true,"yourPaymentReference":"12345"}';
   $jsa = json_decode($js);

    $payment->setAttributeValues(
    array(
        'wallet' => $jsa->wallet,
        "wallet"                => array(
            "encryptedMessage"    => 'RGHbMVZRQ61pSCF6TW3SfyfBZAphwhG6lcS+1E+xeZuYocHHIdlC34YvGHu3vtwQQ66400fLWYc4dmBQqhJmQ0RnsC11P3SLeC5SsrBx4lJARZnktAQdTy66sbjQ5lsxBrF4f50UjoMI9th/ETw+L9lnpUB9latrXIbSYzGUxXLPqkafQDxsdSW0H1++dLyS/1H13v099+OeHsqARsSp',
            "environment"         => 1,
            "ephemeralPublicKey"  => 'BD1TJGGImy7sieGi4RnLt2qHvZJ2eMIo1HAJ1dQsRtx51qgS1n9fE1AMYMj1jY6qPwU7qnUPS0eqda/gBZpucCU\u003d',
            "googleTransactionId" => "36a714a9-7be7-4425-9230-129e5a96a9fe.PROD",
            "instrumentDetails"   => "8523",
            "instrumentType"      => "VISA",
            "publicKey"           => 'BGg0We1s70v/4N/UIzjM3E3UMzTvOb0cI8OaQ/YHUZglw8tSQMEWA923FS6AS01jLwLNdfwUrtRqUTR2jTOdGn0\u003d',
            "tag"                 => '1RsImsO8+/0L6Mxzb5zVOjgn3ibHzjVn8IFpCJaHdOc\u003d',
            "version"             => 1,
        ),
        "yourConsumerReference" => "10154012772362868",
        'yourPaymentReference'  => sha1(time().mt_rand(0, 10000)),
        "amount"                => 1.01,
        "currency"              => "GBP",
        "clientDetails"         => array(
            "key"               => "someKey",
            "value"             => "somevalue",
            "OS"                => "Android v1.0.2",
            "DeviceModel"       => "someOldPhone",
            "CultureLocale"     => "GB",
            "Serial"            => null,
            "SslPinningEnabled" => false,
            "IsRoaming"         => false,
            "NetworkName"       => null,
            "Rooted"            => false,
            "KDeviceId"         => "someId",
            "VDeviceId"         => "someId",
        ),
        "judoId" => "100153915"
    ));
```
**Note:** Please make sure that you are using a unique Consumer Reference for each different consumer, and a unique Payment Reference for each transaction.

##### Validating the payment
If you need to check a payment before actually processing you can send validate request and we'll perform our internal checks without sending it to consumer's bank.

```php
    $response = $payment->validate();
    if ($response['code'] === 20) {
        echo 'Validation passed successfully.';
    } else {
        echo 'There were some problems while processing your request';
    }
```
_Please note we can only check the card payment against our own systems. Your payment may still be declined by your consumer's issuing bank._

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
    [yourPaymentReference] => 12345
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
            [yourConsumerReference] => 12345
        )

    [risks] => Array
        (
            [postCodeCheck] => UNKNOWN
        )
)
```
**It is also important to handle different exceptions in your code. See our [Error handling section](Error-handling).**