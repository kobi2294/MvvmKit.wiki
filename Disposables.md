# The Disposables Package
This package contains classes that help to easily create objects that take advantage of the `IDisposable` pattern, and the `using` keyword. Use the static class `Disposables` and it's methods, to create various objects that implement the `IDisposable` interface, and perform all different types of logic when they are disposed.

# Classes in this package
## BaseDisposable

* Has `IsDisposed` property to check if the object was already disposed
* Has `Validate()` method, that should throws an exception if the object was already disposed
* Has an oberridable `OnDisposed` method that is called when it is disposed.

