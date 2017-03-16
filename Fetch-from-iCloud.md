Updated objects from Core Data can be fetched with method `CloudCore.fetchAndSave(...)` which have several implementations and use cases.

## Push notification
If application receives push notification from CloudKit, CloudCore framework extracts CloudKit database from notification to make less network requests, you need to call that method inside `didReceiveRemoteNotification`: 

```swift
static func fetchAndSave(using userInfo: NotificationUserInfo, container: NSPersistentContainer, error: ErrorBlock?, completion: @escaping (_ fetchResult: FetchResult) -> Void)
```

First off check if received notification is from CloudKit (so you can do your own actions if it is other notification), log errors and call completionHandler. `completion` block of `fetchAndSave` method is called always even errors were occurred.

`FetchResult` enum is similar to `UIBackgroundFetchResult` and can be easily converted to it, it is useful at AppDelegate.swift.

###### Example code
```swift
func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable : Any], fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {
	if CloudCore.isCloudCoreNotification(withUserInfo: userInfo) {
		CloudCore.fetchAndSave(using: userInfo, container: self.persistentContainer, error: { error in
			NSLog("CloudKit fetch error: %@", error.localizedDescription)
		}, completion: { (fetchResult) in
			completionHandler(fetchResult.uiBackgroundFetchResult)
		})
	}
}
```

## Force update
Sometimes you may want to update changed data from iCloud manually (e.g. you're on simulator and don't receive push notification, or if you want to make a refresh button).

```swift
fetchAndSave(container: NSPersistentContainer, error: ErrorBlock?, completion: (() -> Void)?)
```

💡 You can re-download data fully (if you believe it is a sync error) if you reset tokens.

## Using `Operation`
CloudCore relies on operations heavily so you can use it instead of methods above, you will receive control over quality of service for example.

```swift
let operation = FetchAndSaveOperation(from databases: [CKDatabase], persistentContainer: NSPersistentContainer, tokens: Tokens)
operation.errorBlock = { error in
	print("\(error)")
}
operation.qualityOfService = .userInitiated
operation.start()
```

If database or tokens are not defined, default values will be used (all databases, CloudCore.tokens).