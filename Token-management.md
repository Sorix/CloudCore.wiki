CloudCore uses smart-sync to upload or download only changed data.

> Let's imagine that you have `Profile` object with a lot of fields including avatar. If you change `name` attribute only text information for that attribute will be uploaded to iCloud (that works for downloads too), so application don't waste bandwidth for uploading all other object's information like big images with avatars.

To detect what data is new and old framework uses CloudKit's `CKToken` objects and it is needed to be loaded every time application launches and saved on exit.

Framework stores tokens in 2 places:

* singleton `Token` object (usually stored in `NSUserDefaults`), it is your responsibility to save it
* tokens per record inside *Record Data* attribute, it is managed automatically you don't need to take any actions about that token

Tokens is stored inside CloudCore as singleton:

```swift
class CloudCore {
	public static var tokens = Tokens.loadFromUserDefaults()
}
```

### Load tokens
`Token` is automatically loaded on CloudCore initialization from User Defaults, but you may override storage if you want, see *Custom storage* section.

### Save tokens
You need to save `Token` on application exit so they can be loaded on next app launch time.

```swift
func saveToUserDefaults(forKey: String = CloudCore.config.userDefaultsKeyTokens)
```

### Custom storage
For both load and save methods you may specify custom User Defaults keys or you may use own storage (keychain for example is you're working as agent 007). `Tokens` is comptabile with `NSCoding` protocol and also has 2 useful methods for you to help in customization:

```swift
static func loadFromUserDefaults(fromKey: String = CloudCore.config.userDefaultsKeyTokens) → Tokens
func saveToUserDefaults(forKey: String = CloudCore.config.userDefaultsKeyTokens)
```

## Example
###### AppDelegate.swift
```swift
func applicationDidEnterBackground(_ application: UIApplication) {
	CloudCore.tokens.saveToUserDefaults()
}
```