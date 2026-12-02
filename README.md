# signalk-sonoff-ewelink
Signal K Plugin For Sonoff/eWeLink devices

Support for eWeLink switches running the factory firmware.

Devices must first be added using the eWeLink app.

### Authentication Setup

#### Option A: your own eWeLink app (recommended)

eWeLink expires developer apps from time to time, including the one built into this plugin. With your own free app the plugin logs in by itself:

1. Create a free account at https://dev.ewelink.cc and, in the console, create an app (type OAuth2.0, Standard Role).
2. As its Redirect URL enter this server's login address, for example `http://localhost:3000/plugins/signalk-sonoff-ewelink/oauth` (use the address you open Signal K with).
3. In the plugin configuration fill in **eWeLink App ID**, **eWeLink App Secret** and the same **eWeLink Redirect URL**, and save.
4. Open `http://localhost:3000/plugins/signalk-sonoff-ewelink/login` in a browser where you are logged in to Signal K, log in with your eWeLink account and authorise the app.

The token is saved in "Authentication Info" and refreshed by the plugin while it runs, so it does not expire as long as the server is on. If the server is off for longer than the refresh token lasts (about 60 days), open the login page again.

#### Option B: paste a token

Get a token at [http://ewelink.scottbender.net:8000/login], or anywhere else, and paste it into "Authentication Info". It looks like:

```
{
  "accessToken": "xxxx",
  "atExpiredTime": 1752868504748,
  "refreshToken": "xxxxx",
  "rtExpiredTime": 1755460504807,
  "region": "us"
}
```

A token made with your own app (Option A) needs that app's App ID and App Secret in the configuration too.

Note that you can only have one accessToken per ewelink account, so If you multiple sk servers running this, make sure you use the same auth info.


### Tested Hardware

- [Sonoff 4CH Pro R3](https://sonoff.tech/product/wifi-diy-smart-switches/4chr3-4chpror3)
- Sonoff 4CH Pro R2
- [Sonoff L1 Lite LED Strip](https://sonoff.tech/product/wifi-smart-lighting/l1-lite) (Cloud only)
- BASICR2

It should work with other Sonoff/eWeLink switches, but no others have been tested.

### How it works

The plugin can use the eWeLink cloud to communicate with the device, or it can use local LAN mode

The plugin must log in to the eWeLink cloud at least once to use local LAN mode (or if new devices are added).

Once it gets to the cloud once, local LAN mode will work without an internet connection.
