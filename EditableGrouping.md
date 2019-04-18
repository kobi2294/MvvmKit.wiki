# Editable Grouping class
Provides an editable implementation of the `IGrouping<K, T>` interface. This means you can set the key on the constructor (not changeable), and then add values.

## Details
* Use the `Key` property to read the key
* Use the `Count` property to read the number of values
* Use the `Add` and `Remove` Methods to add or remove values
* Use the `ContainesValue` Method to check if the groupings contains a specific value
* Use the `RemoveWhere` method to remove multiple elements according to provided predicate
* Use the `Reset` method to replace the list of values with an alternative list

