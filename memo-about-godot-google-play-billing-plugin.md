Godot-exported android apps can enable in-app-purchase functions using [godot-google-play-billing plugin](https://github.com/godotengine/godot-google-play-billing).

This plugin uses [Google Play Billing library](https://developer.android.com/google/play/billing) under the hood.

There are [the plugin documentation](https://docs.godotengine.org/en/stable/tutorials/platform/android/android_in_app_purchases.html)
and [a plugin's sample project](https://github.com/godotengine/godot-demo-projects/tree/master/mobile/android_iap).

Following things were found when trying the sample code.

- In the exported app from the sample project, 'query_purchases_response' signal didn't work.
    - It meant that 'query purchase' process did't have its result.
    - Since 'acknowlegePurchase' process didn't execute, which had to be executed to confirm the payment after the signal, the app was in the status that it could wrongly buy non-consumable items many times.
    - Querying sku details, purchasing an item and consuming an item worked but querying purchases didn't.
    - Following log appeared in Android Emulator's log.
        ``` 2022-06-17 18:32:36.619 10198-10251/okinawa.flat_e.in_app_purchases E/godot: ERROR: In Object of type 'JNISingleton': Attempt to connect nonexistent signal 'query_purchases_response' to method 'Control._on_query_purchases_response'. ```
- It became to work after using plugin ```GodotGooglePlayBilling.X.X.X.release.aar``` and ```GodotGooglePlayBilling.gdap``` files that were built from the plugin source code.
    - the app crashed when replacing only aar file.
- The app's billing process worked on not only a device the app installed via Google play but also an Android emulator after that the app registered into Google play console and in-app-item were configured.

Environment:
- Godot 3.4.4
- godot-google-play-billing plugin ```GodotGooglePlayBilling.X.X.X.release.aar``` and ```GodotGooglePlayBilling.gdap```
    - 1.0.1: downloaded, didn't work
    - 1.1.2: built from the source code, worked



Reference:

- [GodotGooglePlayBilling not working https://godotengine.org/qa/84232/godotgoogleplaybilling-not-working](https://godotengine.org/qa/84232/godotgoogleplaybilling-not-working)
