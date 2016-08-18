When making a payment, there are two different scenarios that can arise.

1. ValidationError can happen when you haven’t filled in all required fields in the model.
2. ApiException can happen if your request is sent to the partner’s API and returns unsuccessful response. See [API error messages](https://www.judopay.com/docs/v5/api-reference/api-error-messages/).

It is important to handle all of the different exceptions in your code.

```php
	try {
		$response = $payment->create();
	} catch (\Judopay\Exception\ValidationError $e) {
		// There were missing or invalid fields
		echo $e->getSummary();
		print_r($e->getModelErrors()); // Array of model errors
	} catch (\Judopay\Exception\ApiException $e) {
	    // Judo API exception
		echo $e->getSummary();
		print_r($e->getFieldErrors()); // Array of field errors if they are
	} catch (\Exception $e) {
	    // A problem occurred outside the Judopay SDK
	}
```