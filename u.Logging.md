
**IMPORTANT: DO NOT SEND CUSTOM EVENTS BEFORE THE CONNECT/INITIALIZATION process. The initialization must come before any custom events are sent.**




## Custom Events

You can use the Tenjin SDK to pass a custom event using the `sendEventWithName` function.

You can use these to pass Tenjin custom interactions with your app to tie this to user level cost from each acquisition source that you use through Tenjin's platform. 

```as3
// send a particular event for when someone swipes on a part of your app
TenjinSDK.instance.sendEventWithName( "swipe_right" );
```


### Events with Values

Custom events can also pass a value. Tenjin will use this value as a count or sum for all custom events with the same event name. The value MUST BE AN INTEGER. If the eventValue is not an integer, Tenjin will not send the event.

To send an event with a value use the `sendEventWithNameAndValue` function:

```as3
TenjinSDK.instance.sendEventWithNameAndValue( "test_event_value", 12 );
```





## Purchases

To log a purchase use the `transaction()` function and pass in the relevant purchase information:

- `productId` -> The name or ID of your product
- `currencyCode` -> The currency of your unit price
- `price` -> The price of each product
- `quantity` -> The number of products that are counted for this purchase event


For example:

```as3
TenjinSDK.instance.transaction(
        "com.distriqt.test.pack1",
        "AUD",
        0.99,
        1
);
```

Total Revenue calculated is: TotalRevenue = quantity * price


### Subscriptions

Please note that you are responsible to send subscription transaction one time during each subscription interval (i.e. For example, for a monthly subscription, you will need to send us 1 transaction per month).


