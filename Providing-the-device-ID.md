The Judopay platform uses a unique Device ID for recognizing a mobile device and preventing fraud in real-time.

When the user performs an action from your mobile app that triggers a payment on your backend, you should gather the Device ID from the mobile device send it up to your backend and to include with the request to Judo. This guide will explain the steps.

1. Depending on your mobile app, follow the guide for integrating DeviceDNA for iOS or Android.

2. With the `deviceIdentifier`, `key` and `value` send these values up to your API.

3. Create a payment request and include the strings in the `clientDetails` section.