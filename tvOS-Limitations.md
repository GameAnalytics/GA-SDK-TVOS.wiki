tvOS **does not have a persistent reliable local storage** like on iOS devices. This affects how the SDK will behave compared to iOS.


Key / Value storage
------------
The iOS SDK will store certain key/values across sessions using a local database. As this cannot be done on tvOS the SDK is using the [NSUserDefaults](https://developer.apple.com/library/mac/documentation/Cocoa/Reference/Foundation/Classes/NSUserDefaults_Class/). The following fields are used when needed. 

- ga_tvos_dimension01
- ga_tvos_dimension02
- ga_tvos_dimension03
- ga_tvos_gender
- ga_tvos_fb
- ga_tvos_birthyear
- ga_tvos_session_num
- ga_tvos_transaction_num

Event queuing 
------------
The SDK will queue events in a **memory database** (instead of a file on iOS) and send these periodically in a low priority thread. 

If the device is offline it will gather these events in memory until a connection is established. If the device does not come online before the app is stopped then these events will be lost. 

As most AppleTV will be fixed at either being offline or online it should work fine.

Progression event attempt counts 
------------
It is **not possible to count unique progression attempts** on tvOS due to the limitations on local storage and the nature of [NSUserDefaults](https://developer.apple.com/library/mac/documentation/Cocoa/Reference/Foundation/Classes/NSUserDefaults_Class/). This will result in **Level Attempts** metrics being displayed inaccurately in our tool.

<br>

[**NEXT &nbsp;→**](Configure Xcode)
