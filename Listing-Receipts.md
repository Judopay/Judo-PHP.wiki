Check that you have [initialized the SDK](Initializing-the-SDK) before attempting to make a transaction.

To list some kind of transaction you need to get valid model and then call ```all()``` function. It has 3 parameters:
 - $offset - The start point in the sorted list of records from which the results set will start
 - $pageSize - The number of records to display per page
 - $sort - Determines how the list is sorted (time-descending or time-ascending)

Models that has listing available are:
 - Transaction
 - Payment
 - Preauth
 - Refund

##### Example: list payments
```php
$payment = $judopay->getModel('Payment');

$resultLastTen = $payment->all();
$resultFirstTwenty = $payment->all(0, 20, 'time-ascending');
```