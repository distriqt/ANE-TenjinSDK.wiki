
## Initialise the SDK

To initialise the SDK call the `init` function and pass your Tenjin SDK API Key.


```as3
TenjinSDK.instance.init( TENJINSDK_KEY );
```


Once initialised you then must connect to the SDK by calling the `connect` function.

```as3
TenjinSDK.instance.connect();
```




## GDPR

As part of GDPR compliance, with Tenjin's SDK you can opt-in, opt-out devices/users, or select which specific device-related params to opt-in or opt-out. 

This should be set before calling `connect()`.

To opt in call the `optIn()` function and to opt out call the `optOut()` function.
`optOut()` will not send any API requests to Tenjin and will not process any events.


Eg:

```as3
TenjinSDK.instance.init( TENJINSDK_KEY );

if (userHasOptedIn)
{
    TenjinSDK.instance.optIn();
}
else 
{
    TenjinSDK.instance.optOut();
}

TenjinSDK.instance.connect();
```

To opt-in/opt-out specific device-related parameters, you can use the `optInParams()` or `optOutParams()`. `optInParams()` will only send device-related parameters that are specified. `optOutParams()` will send all device-related parameters except ones that are specified. Please note that we require at least `ip_address`, `advertising_id`, `developer_device_id`, `limit_ad_tracking`, `referrer` (Android), and `iad` (iOS) to properly track devices in Tenjin's system. If you plan on using Google, you will also need to add: `platform`, `os_version`, `locale`, `device_model`, and `build_id`.

If you want to only get specific device-related parameters, use `optInParams()`. In example below, we will only these device-related parameters: `ip_address`, `advertising_id`, `developer_device_id`, `limit_ad_tracking`, `referrer`, and `iad`:

```as3
TenjinSDK.instance.init( TENJINSDK_KEY );

TenjinSDK.instance.optInParams([
    Param.IP_ADDRESS, 
    Param.ADVERTISING_ID, 
    Param.DEVELOPER_DEVICE_ID, 
    Param.LIMIT_AD_TRACKING,
    Param.REFERRER,
    Param.IAD
]);

TenjinSDK.instance.connect();
```

The `Param` class defines some of the most common parameters for easy reference.


If you want to send ALL parameters except specfic device-related parameters, use `optOutParams()`. In example below, we will send ALL device-related parameters except: `locale`, `timezone`, and `build_id` parameters.


```as3
TenjinSDK.instance.init( TENJINSDK_KEY );

TenjinSDK.instance.optOutParams([
    Param.LOCALE, 
    Param.TIMEZONE, 
    Param.BUILD_ID 
]);

TenjinSDK.instance.connect();
```

