You can edit some CloudCore's settings by creating struct of type `CloudCoreConfig` and set it:
```swift
var customConfig = CloudCoreConfig()
customConfig.publicSubscriptionIDPrefix = "CustomApp"
CloudCore.config = customConfig
```

### Default values
```swift
struct CloudCoreConfig {
	/// RecordZone inside private database to store CoreData
	public var zoneID = CKRecordZoneID(zoneName: "CloudCore", ownerName: CKCurrentUserDefaultName)
	/// subscriptionID's prefix for custom CKSubscription in public databases
	var publicSubscriptionIDPrefix = "CloudCore-"

	// MARK: - Core Data

	// Default attribute names will be used if no User Info defined
	public var defaultAttributeNameRecordID = "recordID"
	public var defaultAttributeNameRecordData = "recordData"

	// MARK: - User Default keys
	public var userDefaultsKeyTokens = "CloudCoreTokens"
	public var userDefaultsKeyIsSetuped = "CloudCoreIsSetuped"
}
```

*💡 Changes in configuration are optional and they are not required in most cases.*