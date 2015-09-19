Here's a somewhat maintained dump of the task at hand to get from Unreal to Python API

* Basic types
    * :green_apple: `uint8`, `uint16`, `uint32`, `uint64`, `int8`, `int16`, `int32`, `int64`
    * :green_apple: `ANSICHAR`, `CHAR8`, `CHAR16`, `CHAR32`
    * `WIDECHAR`, `TCHAR`
* `TArray<>`
* :green_apple: `FName`
* `FModuleManager`
* `FAssetRegistryModule`, `IAssetRegistry` to read `.uasset` and `.umap` from disk
* `UObject`, `UProperty` manipulation
* Kismet2 editor and graph manipulation. `UK2Node`, `UEdGraph` etc