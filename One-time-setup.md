Before using framework's functionality you need to perform one-time (per application installation) setup to:

* Create custom Record Zone for storing your data.
* Subscribe for push notifications that will be fired by CloudKit when any data at iCloud is changed. That will be hidden push notifications, that's why you don't need to ask user's permission for push notifications.

The best part is to call that setup inside *AppDelegate.swift* file, also it may be good idea to that method on iCloud welcome/setup/enable view of your application.

Because that setup is needed to be performed only one-time you can check if setup was already performed by checking `CloudCoreSetup.isSetuped`.

To perform setup you may call `.performSetup` method.

```swift
public func performSetup(error: ErrorBlock? = nil, completion: ((_ success: Bool) -> Void)? = nil)
```

## Example
```swift
func observeCoreDataChanges() {
	if CloudCoreSetup.isSetuped {
		CloudCore.observeCoreDataChanges(persistentContainer: self.persistentContainer, errorDelegate: nil)
	} else {
		// If it is first-time run - perform setup
		CloudCoreSetup().performSetup(error: { (error) in
			NSLog("CloudCore setup error: \(error)")
		}, completion: { success in
			// Setup completed, if it was successfull observe changes
			if !success { return }
			CloudCore.observeCoreDataChanges(persistentContainer: self.persistentContainer, errorDelegate: nil)
		})
	}
}
```