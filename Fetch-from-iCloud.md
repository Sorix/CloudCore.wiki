Updated objects from Core Data can be fetched with method `CloudCore.fetchAndSave(...)` which have several implementations and use cases.

### Push notification
If application receives push notification from CloudKit, CloudCore framework may use data from that notification to make less network requests, you need to call that method inside `didReceiveRemoteNotification`: 

```swift
static func fetchAndSave(using userInfo: NotificationUserInfo, container: NSPersistentContainer, error: ErrorBlock?, completion: @escaping (_ fetchResult: FetchResult) -> Void)
```

First off check if received notification is from CloudKit (so you can do your own actions if it is other notification), log errors and call completionHandler. `completion` block of `fetchAndSave` method is called always even errors were occurred.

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

### Force update
Sometimes you may want to update changed data from iCloud manually (e.g. you're on simulator and don't receive push notification, or if you want to make refresh button). You may do it with calling `fetchAndSave` method without notification's user info parameter.

```swift
static func fetchAndSave(container: NSPersistentContainer, error: ErrorBlock?, completion: ((FetchResult) -> Void)?)
```

### Enumeration `FetchResult`
Completion of all methods returns custom enum `FetchResult` which contains results of fetch operation. `FetchResult` may be easily converted to `UIBackgroundFetchResult`, that is useful at to pass it to completionHandler of background fetch requests.

```swift
public enum FetchResult: UInt {
	case newData = 0
	case noData = 1
	case failed = 2
}

// Example conversion to UIBackgroundFetchResult
let uiFetchResult = fetchResult.uiBackgroundFetchResult
```