## Description
The `Asset` class represents a generic asset with a name-value pair.

## Properties
- `Name`: A string representing the name of the asset.
- `Value`: A string representing the value of the asset.

## Constructors
- `Asset()`: Initializes a new instance of the `Asset` class with default values.
- `Asset(string name, string value)`: Initializes a new instance of the `Asset` class with the specified name and value.

## Remarks
The `Asset` class is a simple container for storing data. It is useful for representing assets that have a name and a value, such as configuration settings, resources, or metadata. You can create a new instance of the `Asset` class by calling one of its constructors and passing in the appropriate parameters. Once you have created an instance of the `Asset` class, you can access its properties to get or set the name and value of the asset. For example:
```csharp
Asset asset = new Asset("Color", "Red");
Console.WriteLine(asset.Name); // Output: "Color"
Console.WriteLine(asset.Value); // Output: "Red"
```
