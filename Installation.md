- Requires:
    - iOS 8 SDK and above
    - Swift 1.2
- Dependencies:
    - [GCDKit](https://github.com/JohnEstropia/GCDKit)

### Install with Cocoapods
```
pod 'CoreStore'
```
This installs CoreStore as a framework. Declare `import CoreStore` in your swift file to use the library.

### Install with Carthage
```
github "JohnEstropia/CoreStore" >= 0.2.0
```

### Install as Git Submodule
```
git submodule add https://github.com/JohnEstropia/CoreStore.git <destination directory>
```
Drag and drop **CoreStore.xcodeproj** to your project.

#### To install as a framework:
Drag and drop **CoreStore.xcodeproj** to your project.

#### To include directly in your app module:
Add all *.swift* files to your project.


## Contents
- [[TL;DR (a.k.a. sample codes)]]
- [[Architecture]]
- CoreStore Tutorials (All of these have demos in the **CoreStoreDemo** app project!)
    - [[Setting up]]
    - [[Migrations]]
        - Incremental migrations
    - [[Saving and processing transactions]]
        - Transaction types
            - Asynchronous transactions
            - Synchronous transactions
            - Detached transactions
        - Creating objects
        - Updating objects
        - Deleting objects
    - [[Fetching and querying]]
        - `From` clause
        - Fetching
            - `Where` clause
            - `OrderBy` clause
            - `Tweak` clause
        - Querying
            - `Select<T>` clause
            - `GroupBy` clause
    - [[Logging and error handling]]
    - [[Observing changes and notifications]]
        - Observe a single object
        - Observe a list of objects
- [[Installation]]
- [[Changesets]]
    - Upgrading from v0.2.0 to 1.0.0