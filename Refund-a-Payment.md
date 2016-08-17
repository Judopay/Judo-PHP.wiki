Collecting a pre-auth requires that you have the ```receiptId``` and ```amount``` of the pre-auth transaction. Check that you have [initialized the SDK](Initializing-the-SDK) before attempting to make a transaction.

##### Creating new refund
To refund money you need to create and fill Refund model:
```php
    //$responsePayment - successful payment response
    $refund = $judopay->getModel('Refund');
    $refund->setAttributeValues(
        array(
            'receiptId' => $responsePayment['receiptId'],
            'yourPaymentReference' => 'xxxxxx',
            'amount' => 10.00,
        )
    );
```
You can check on the required fields and the format of each field in the [Judopay REST API reference](https://www.judopay.com/docs/v5/api-reference/restful-api/#post-refund).

##### Validating the refund
If you need to check a refund before actually processing you can send validate request and we'll perform our internal checks without sending it to consumer's bank.

```php
    $response = $refund->validate();
    if ($response['code'] === 20) {
        echo 'Validation passed successfully.';
    } else {
        echo 'There were some problems while processing your request';
    }
```
_Please note we can only check the card payment against our own systems. Your payment may still be declined by your consumer's issuing bank._

##### Check the refund result
And after that you need to send the request to the API. Your code will look like that:
```php
    $response = $refund->create();
    if ($response['result'] === 'Success') {
        echo 'Refund successfully';
    } else {
        echo 'There were some problems while processing your refund';
    }
```
If the refund is successful, you'll receive a response array like this:
```php
Array
(
    [receiptId] => xxxxxxxxxx
    [originalReceiptId] => xxxxxxxx
    [yourPaymentReference] => xxxxxx
    [type] => Refund
    [createdAt] => 2016-08-17T12:44:55.4751+01:00
    [result] => Success
    [message] => Refund successful
    [judoId] => xxxxxxxxxx
    [merchantName] => xxxxxxx
    [appearsOnStatementAs] => xxxxxxxxxx    
    [originalAmount] => 10.00
    [netAmount] => 0.00
    [amount] => 10.00
    [currency] => GBP
    [cardDetails] => Array
        (
            [cardLastfour] => 3436
            [endDate] => 1216
            [cardToken] => xxxxxxxxxxxxxx
            [cardType] => 1
        )

    [consumer] => Array
        (
            [consumerToken] => xxxxxxxxx
            [yourConsumerReference] => xxxxxx
        )
)
```
**Also important to handle different exceptions in your code. See more details in our [Error handling section](Error-handling).** 