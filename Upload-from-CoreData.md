CloudCore observes save notifications for contextes without parents, because saving of that context results writing information to disk or memory. After context is saved, CloudCore begins to transfer data to iCloud.

I recommend add observer inside AppDelegate's `application(_:didFinishLaunchingWithOptions:)` method, but you can do it anywhere you want.

Observing is initialized by that method of CloudCore:

```swift
static func observeCoreDataChanges(persistentContainer: NSPersistentContainer, errorDelegate: CloudCoreErrorDelegate?)
```

#### Stop observing
You can stop observing by calling `CloudCore.removeCoreDataObserver()`.

#### Errors

All errors that were occurred during upload process will be reported to `errorDelegate` and will contain `Error` object.

```swift
protocol CloudCoreErrorDelegate {
	func cloudCore(saveToCloudDidFailed error: Error)
}
```

## Example

###### AppDelegate.swift
```swift
import CloudCore

class AppDelegate: UIResponder, UIApplicationDelegate, CloudCoreErrorDelegate {
	func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
		/// other code
		CloudCore.observeCoreDataChanges(persistentContainer: self.persistentContainer, errorDelegate: self)
		return true
	}
	
	func cloudCore(saveToCloudDidFailed error: Error) {
		// log or display error
		print("\(error)")
	}
}
```