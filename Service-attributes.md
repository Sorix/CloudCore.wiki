CloudCore stores some CloudKit information in database objects, so you need so add several service attributes to your Core Data model.

CloudCore identifies that service attributes by User Info keys, for each service attribute you need to create new one in Model Editor, set their type, set User Info key & value.

Currently framework uses such attributes:

1. *Record Data* attribute with `Binary` type. User Info key is `CloudCoreType`, value is `recordData`.
2. *Record ID* attribute with `String` type. User Info key is `CloudCoreType`, value is `recordID`.

![Model editor User Info](readme_userinfo.png)

If entity hasn't all attributes it won't be synced to iCloud.

### 💡 Tips

* You can name attribute as you want, value of User Info is not changed (you can create attribute `myid` with User Info: `CloudCoreType: recordID`)
* I recommend to mark *Record ID* attribute as `Indexed`, that can speed up updates in big databases.
* *Record Data* attribute is used to store archived version of `CKRecord` with system fields only (like timestamps, tokens), so don't worry about size, no real data will be stored here.