The Judopay platform uses a unique Device ID for recognizing a mobile device and real-time fraud prevention.

When a user of your mobile app performs an action that triggers a payment on your backend, you should gather the Device ID from the mobile device send it up to your backend to include with the request to Judo. This guide will explain the steps.

1. Depending on your mobile app, follow the getting started guide for integrating DeviceDNA for iOS or Android.

2. With the `deviceIdentifier`, `key` and `value` returned, send these values up to your API.

3. Create a payment request and include the strings in the `clientDetails` section