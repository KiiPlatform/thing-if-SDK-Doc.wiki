1. Create ThingIFAPI(especially for Android) 
* Android
```java
ThingIFAPI api;

KiiApp app = new KiiApp("___APPID___", "___APPKEY___", Site.JP);
ThingIFAPI.Builder builder = ThingIFAPI.Builder.newBuilder(getApplicationContext(), app, owner);
builder.registerAction("___ALIAS1___", "___ALIAS1_ACTION___", Alias1Action.class);
api = builder.build();
```
* iOS
```swift
let app = KiiApp("___APPID___", appKey: "___APPKEY___", site: .jp)
let api = ThingIFAPI(api, owner: owner)
```

2. Execute Onboard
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