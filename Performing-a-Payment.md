Before you make a payment please check if your [SDK is initialized](Initializing-the-SDK)

##### Create a payment
To make a new payment with full card details:
```php
    $payment = $judopay->getModel('Payment');
    $payment->setAttributeValues(
        array(
            'judoId' => 'your_judo_id',
            'yourConsumerReference' => '12345',
            'yourPaymentReference' => '12345',
            'amount' => 1.01,
            'currency' => 'GBP',
            'cardNumber' => '4976000000003436',
            'expiryDate' => '12/15',
            'cv2' => 452
        )
    );
```
**Note:** Please make sure that you are using a unique Consumer Reference for each different consumer, and a unique Payment Reference for each transaction.

You can check on the required fields and the format of each field in the [Judopay REST API reference](https://www.judopay.com/docs/v5/api-reference/restful-api/#post-card-payment).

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