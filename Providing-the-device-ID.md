The Judopay platform uses a unique Device ID for recognizing a mobile device and real-time fraud prevention.

When a user of your mobile app performs an action that triggers a payment on your backend, you should gather the Device ID from the mobile device send it up to your backend to include with the request to Judo. This guide will explain the steps.

1. Depending on your mobile app, follow the getting started guide for integrating DeviceDNA for iOS or Android.

2. With the `deviceIdentifier`, `key` and `value` returned, send these values up to your API.

3. Initialize the SDK by creating a Judopay object with your app credentials:
   ```php
   $judopay = new \Judopay(
       array(
           'apiToken' => '<TOKEN>',
           'apiSecret' => '<SECRET>',
           'judoId' => '<JUDO_ID>'
       )
   );
   ```

4. Include the DeviceDNA fields in the `clientDetails` model when performing a payment
   ```php
   $payment = $judopay->getModel('Payment');
   $payment->setAttributeValues(
       array(
           'judoId' => '<JUDO_ID>',
           'yourConsumerReference' => '<CONSUMER_REFERENCE>',
           'yourPaymentReference' => '<PAYMENT_REFERENCE>',
           'amount' => 1.01,
           'currency' => 'GBP',
           'cardNumber' => '4976000000003436',
           'expiryDate' => '12/15',
           'cv2' => 452,
           'clientDetails' => 
               array(
                   'key' => $key,
                   'value' => $value,
                   'deviceIdentifier' => $deviceIdentifier
               )
       )
   );
   ```