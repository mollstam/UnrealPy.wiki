Here's a somewhat maintained dump of the task at hand to get from Unreal to Python API

### API
* Basic types
    * :honey_pot: `uint8`, `uint16`, `uint32`, `uint64`, `int8`, `int16`, `int32`, `int64`
    * :honey_pot: `ANSICHAR`, `CHAR8`, `CHAR16`, `CHAR32`
    * `WIDECHAR`, `TCHAR`
* `TArray<>`
* :honey_pot: `FName`
* `FModuleManager`
* `FAssetRegistryModule`, `IAssetRegistry` to read `.uasset` and `.umap` from disk
* `UObject`, `UProperty` manipulation
* Kismet2 editor and graph manipulation. `UK2Node`, `UEdGraph` etc

***

* :honey_pot: Started
* :green_apple: Done

### Other Stuff
* Testing framework, automatically cython+compile when needed
* Setup tools and pip
* Maintain functionality for UnrealPyEmbed plugin :grimacing:

