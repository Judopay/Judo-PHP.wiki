Before you make a payment please check if your [SDK is initialized](Initializing-the-SDK)

##### Create a payment
To make a new payment with full card details:
```php
    $payment = $judopay->getModel('ApplePayment');
    $payment->setAttributeValues(
    array(
        "pkPayment" => array(
            "token"   => array(
                "paymentInstrumentName" => "Visa 9911",
                "paymentNetwork"        => "Visa",
                "paymentData"           => array(
                    "version"   => "EC_v1",
                    "data"      => "data",
                    "signature" => "signature",
                    "header"    => array(
                        "ephemeralPublicKey" => "ephemeralPublicKey",
                        "publicKeyHash"      => "publicKeyHash",
                        "transactionId"      => "transactionId",
                    ),
                ),
            ),
            "billingAddress"  => null,
            "shippingAddress" => null,
        ),
        "yourConsumerReference" => "12345",
        "yourPaymentReference"  => "12345",
        "judoId"                => "your_judo_id",
        "amount"                => 0.02,
        "currency"              => "GBP",
        "partnerServiceFee"     => 0.0,
        "consumerLocation"      => array(
            "latitude"  => 0.0,
            "longitude" => 0.0,
        ),
        "clientDetails"         => array(
            "OS"                => "iOS 10.0.2",
            "DeviceModel"       => "iPhone",
            "CultureLocale"     => "GB",
            "Serial"            => null,
            "SslPinningEnabled" => false,
            "IsRoaming"         => false,
            "NetworkName"       => null,
            "Rooted"            => false,
            "KDeviceId"         => "B2457385-80EC-42CF-BF22-15E281E6A533",
            "VDeviceId"         => "3ac75d89-8d40-47ce-be8c-905659765f37",
        ),
    )
);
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
    [yourPaymentReference] => xxxxxxxxxxxxxxxxxxxxxx
    [type] => Payment
    [createdAt] => 2016-08-15T12:52:22.5536+01:00
    [result] => Success
    [message] => AuthCode: xxxxxx
    [judoId] => xxxxxxxxxxx
    [merchantName] => xxxxx
    [appearsOnStatementAs] => xxxxxxx    
    [originalAmount] => 0.02
    [netAmount] => 0.02
    [amount] => 0.02
    [currency] => GBP
    [cardDetails] => Array
        (
            [cardLastfour] => "xxxx"
            [endDate] => "xxxx"
            [cardToken] => "xxxxxxxxxxxxxxx"
            [cardType] => 1
        )

    [consumer] => Array
        (
            [consumerToken] => xxxxxxxxxxxx
            [yourConsumerReference] => xxxxxxxxxxxx
        )
    [walletType]: 1
)
```
**It is also important to handle different exceptions in your code. See our [Error handling section](Error-handling).**