Before you make a payment please check if your [SDK is initialized](Initializing-the-SDK)

Card saving is done in a same way as a [card registration](Register-a-Card) but there is a difference - it's done without a hold of £1.01 in the customer’s bank account. You should select this method if you want just to save the card and verify it only in a future use.

##### Saving new card
In order to save a new card you need to perform the request with full card details:
```php
    $saveCard = $judopay->getModel('SaveCard');
    $saveCard->setAttributeValues(
        array(
            'judoId' => 'xxxxxxx',
            'yourConsumerReference' => 'xxxxxx',
            'yourPaymentReference' => 'xxxxxx',
            'cardNumber' => 'xxxxxxxxxxxxxxxxxxxxx',
            'expiryDate' => 'xx/xx',
            'cv2' => xxxx
        )
    );
```
**Note:** Please make sure that you are using a unique Consumer Reference for each different consumer, and a unique Payment Reference for each transaction.

You can check on the required fields and the format of each field in the [Judopay REST API reference](https://www.judopay.com/docs/v5/api-reference/restful-api/#post-save-a-card).

##### Check the result
After you fill SaveCard model you need to send the request to the API. Your code will look like that:
```php
    $response = $saveCard->create();
    if ($response['result'] === 'Success') {
        echo 'Card registered successfully';
    } else {
        echo 'There were some problems while processing your request';
    }
```
If card is sucessfully saved, you'll receive a response array like this:
```php
Array
(
    [receiptId] => xxxxxxx
    [yourPaymentReference] => Judo_RegisterCard_636071243608010864
    [type] => Register
    [createdAt] => 2016-08-18T13:39:20.9885+01:00
    [result] => Success
    [message] => Register Card
    [judoId] => xxxxxxxxx
    [merchantName] => xxxxx
    [appearsOnStatementAs] => xxxxxxxx    
    [originalAmount] => 0.00
    [netAmount] => 0.00
    [amount] => 0.00
    [currency] => GBP
    [cardDetails] => Array
        (
            [cardLastfour] => 3436
            [endDate] => 1220
            [cardToken] => xxxxxxxxxxxxxxxxxxxxxxxx
            [cardType] => 1
        )

    [consumer] => Array
        (
            [consumerToken] => xxxxxxxxxxxxxxx
            [yourConsumerReference] => xxxxx
        )

    [risks] => Array
        (
            [postCodeCheck] => UNKNOWN
        )
)
```
After that you need to save ```cardToken``` and ```consumerToken``` values to perform a [Token Payments](Performing-a-Token-Payment) or [Token Pre-auth](https://github.com/JudoPay/PhpSdk/wiki/Performing-a-Token-Pre-Authorization).

**It is also important to handle different exceptions in your code. See our [Error handling section](Error-handling).**