1. Create ThingIFAPI(especially for Android) 

* Android
```java
KiiApp app = new KiiApp("___APPID___", "___APPKEY___", Site.JP);
ThingIFAPI.Builder builder = ThingIFAPI.Builder.newBuilder(getApplicationContext(), app, owner);
builder.registerAction("___ALIAS1___", "___ALIAS1_ACTION1___", Alias1Action1.class);
builder.registerAction("___ALIAS1___", "___ALIAS1_ACTION2___", Alias1Action2.class);
ThingIFAPI api = builder.build();
```

* iOS
```swift
let app = KiiApp("___APPID___", appKey: "___APPKEY___", site: .jp)
let api = ThingIFAPI(app, owner: owner)
```

* JS
```javascript
let ThingIF = require('thing-if.js');

const app = new ThingIF.App("___APPID___", "___APPKEY___", ThingIF.Site.JP);
const api = new ThingIF.ThingIFAPI(owner, accessToken, app);
```

2. Execute Onboard

* Android
```java
try {
  String vendorThingID = "nbvadgjhcbn";
  String thingPassword = "123456";
  OnboardWithVendorThingIDOptions.Builder builder = new OnboardWithVendorThingIDOptions.Builder();
  builder.setThingType("AirConditioner");
  builder.setFirmwareVersion("v1");
  builder.setThingProperties(new JSONObject());
  builder.setLayoutPosition(LayoutPosition.STANDALONE);
  OnboardWithVendorThingIDOptions options = builder.build();
  api.onboard(vendorThingID, thingPassword, options);
} catch (ThingIFException e) {
  // Handle the error.
}
```

* iOS
```swift
let vendorThingID = "nbvadgjhcbn"
let thingPassword = "123456"
let thingType = "AirConditioner"
let options = OnboardWithVendorThingIDOptions(thingType, firmwareVersion: "v1", thingProperties: nil, posision: .standalone)
api.onboardWith(vendorThingID: vendorThingID, thingPassword: thingPassword, options: options, completionHandler: { (target, error) -> Void in
  if error != nil {
    // Handle the error.
    return
  }
})
```

* JS
```javascript
```

3. Update thing type 
4. Update firmware version 
5. Command Operations
  - Post new Command (create alias action)
  - get Command (handle action result) 
6. Trigger Operations
  - post command trigger(state predicate)
  - patch command trigger(state predicate)
7. Query thing states
  - ungrouped query
  - grouped query
  - aggregate