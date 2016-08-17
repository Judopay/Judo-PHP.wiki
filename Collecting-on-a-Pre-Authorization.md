Collecting a pre-auth requires that you have the ```receiptId``` and ```amount``` of the pre-auth transaction. Check that you have [initialized the SDK](https://github.com/JudoPay/Judo-Android/wiki/Initializing-the-SDK) before attempting to make a transaction.

##### Creating new collection
To collect pre-auth funds you need to create and fill Collection model:
```php
//$responsePreauth - successful pre-authorization response
$collection = $judopay->getModel('Collection');
$collection->setAttributeValues(
    array(
        'receiptId' => $responsePreauth['receiptId'],
        'yourPaymentReference' => 'xxxxxx',
        'amount' => 10.00,
    )
);
```
You can check on the required fields and the format of each field in the [Judopay REST API reference](https://www.judopay.com/docs/v5/api-reference/restful-api/#post-collection).

##### Validating the collection
If you need to check a collection before actually processing you can send validate request and we'll perform our internal checks without sending it to consumer's bank.

```php
    $response = $collection->validate();
    if ($response['code'] === 20) {
        echo 'Validation passed successfully.';
    } else {
        echo 'There were some problems while processing your request';
    }
```
_Please note we can only check the card payment against our own systems. Your payment may still be declined by your consumer's issuing bank._

##### Check the collection result
And after that you need to send the request to the API. Your code will look like that:
```php
    $response = $collection->create();
    if ($response['result'] === 'Success') {
        echo 'Successfully collected';
    } else {
        echo 'There were some problems while processing your collection';
    }
```
If the collection is successful, you'll receive a response array like this:
```php
Array
(
    [receiptId] => xxxxxxxxxx
    [originalReceiptId] => xxxxxxxxx
    [yourPaymentReference] => xxxxxxxx
    [type] => Collection
    [createdAt] => 2016-08-17T12:20:29.8003+01:00
    [result] => Success
    [message] => Collection successful
    [judoId] => xxxxxxxxxx
    [merchantName] => xxxxxx
    [appearsOnStatementAs] => xxxxxxxx    
    [originalAmount] => 10.00
    [netAmount] => 10.00
    [amount] => 10.00
    [currency] => GBP
    [cardDetails] => Array
        (
            [cardLastfour] => 3436
            [endDate] => 1216
            [cardToken] => xxxxxxxxxxxxxxxx
            [cardType] => 1
        )

    [consumer] => Array
        (
            [consumerToken] => xxxxxxxxxxx
            [yourConsumerReference] => xxxxxx
        )
)
```
**Also important to handle different exceptions in your code. See more details in our [Error handling section](Error-handling).** 